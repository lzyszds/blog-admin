<script setup lang="ts">
import { message } from "ant-design-vue";
import {
  ReloadOutlined,
  QrcodeOutlined,
  UploadOutlined,
  UndoOutlined,
  TrophyOutlined,
  CheckCircleFilled,
  ExclamationCircleFilled,
  MinusCircleFilled,
  CopyOutlined,
} from "@ant-design/icons-vue";
import dayjs from "dayjs";
import jsQR from "jsqr";

interface AuthStatus {
  authorized: boolean;
  needsRelogin: boolean;
  lastAuthError: string;
  authRefreshedAt: number;
  hasCard: boolean;
  updatedAt: string;
  targetUuid?: string;
}

interface ValorantCard {
  roleName: string;
  tierName: string;
  tierIcon: string;
  rr: number | null;
  kda: string;
  winRate: string;
  headshotRate: string;
  acs: string;
  updatedAt: string;
  stale?: boolean;
}

const baseUrl = import.meta.env.VITE_BASE_URL || "https://api.lzyszds.cn";

const statusLoading = ref(false);
const syncing = ref(false);
const savingTarget = ref(false);
const parsingImage = ref(false);
const qrLoading = ref(false);
const qrDataUrl = ref("");
const qrStatusText = ref("");
const qrStatusType = ref<"info" | "success" | "warning" | "error">("info");
const targetInput = ref("");
const qrFileInput = ref<HTMLInputElement | null>(null);
const isDraggingImage = ref(false);

const authStatus = ref<AuthStatus | null>(null);
const card = ref<ValorantCard | null>(null);

const authStateMeta = computed(() => {
  if (authStatus.value?.authorized && !authStatus.value?.needsRelogin) {
    return { text: "已授权 · 自动续期中", tone: "success" as const };
  }
  if (authStatus.value?.needsRelogin) {
    return { text: "凭证已失效，请重新扫码", tone: "error" as const };
  }
  return { text: "未授权", tone: "default" as const };
});

const statItems = computed(() => {
  const c = card.value;
  const list = [
    { label: "KDA", value: c?.kda || "-" },
    { label: "胜率", value: c?.winRate || "-" },
    { label: "爆头率", value: c?.headshotRate || "-" },
  ];
  if (c?.acs) {
    list.push({ label: "ACS", value: c.acs });
  }
  return list;
});

const copyUuid = async (uuid?: string) => {
  if (!uuid) return;
  try {
    await navigator.clipboard.writeText(uuid);
    message.success("已复制目标 UUID");
  } catch {
    message.warning("复制失败，请手动选中复制");
  }
};

let pollTimer: ReturnType<typeof setInterval> | null = null;

const stopPoll = () => {
  if (pollTimer) {
    clearInterval(pollTimer);
    pollTimer = null;
  }
};

const formatUnix = (ts: number) => {
  if (!ts) return "-";
  return dayjs.unix(ts).format("YYYY-MM-DD HH:mm:ss");
};

const formatIso = (iso: string) => {
  if (!iso) return "-";
  return dayjs(iso).format("YYYY-MM-DD HH:mm:ss");
};

const fetchStatusAndCard = async () => {
  statusLoading.value = true;
  try {
    const [stRes, cardRes] = await Promise.all([
      fetch(`${baseUrl}/api/valorant/status`, { credentials: "include" }).then((r) => r.json()),
      fetch(`${baseUrl}/api/valorant/card`, { credentials: "include" }).then((r) => r.json()),
    ]);
    if (stRes?.code === 200) {
      authStatus.value = stRes.data;
      targetInput.value = stRes.data?.targetUuid || "";
    }
    if (cardRes?.code === 200 && cardRes.data) {
      card.value = cardRes.data;
    }
  } catch (err) {
    console.error("获取掌瓦状态失败:", err);
  } finally {
    statusLoading.value = false;
  }
};

const forceSyncCard = async () => {
  syncing.value = true;
  try {
    const res = await fetch(`${baseUrl}/api/valorant/card?refresh=1`, {
      credentials: "include",
    });
    const json = await res.json();
    if (json?.code === 200 && json.data) {
      card.value = json.data;
      message.success("无畏契约段位数据已同步");
      await fetchStatusAndCard();
    } else {
      message.warning(json?.msg || "同步失败，请先扫码授权");
    }
  } catch (err) {
    message.error("同步请求失败");
  } finally {
    syncing.value = false;
  }
};

const extractUuidFromQrText = (raw: string): string => {
  let decoded = String(raw || "").trim();
  for (let i = 0; i < 3; i++) {
    try {
      const next = decodeURIComponent(decoded);
      if (next === decoded) break;
      decoded = next;
    } catch {
      break;
    }
  }
  const m = decoded.match(/[?&]uuid=(JA-[A-Za-z0-9-]+)/i) || decoded.match(/\b(JA-[A-Za-z0-9-]{8,})\b/i);
  return m ? m[1] : "";
};

const scanCanvasRegion = (
  img: CanvasImageSource,
  sx: number,
  sy: number,
  sw: number,
  sh: number,
  maxSide = 1400,
): string => {
  const scale = Math.min(1, maxSide / Math.max(sw, sh, 1));
  const cw = Math.max(1, Math.round(sw * scale));
  const ch = Math.max(1, Math.round(sh * scale));
  const canvas = document.createElement("canvas");
  canvas.width = cw;
  canvas.height = ch;
  const ctx = canvas.getContext("2d", { willReadFrequently: true });
  if (!ctx) return "";
  ctx.drawImage(img, sx, sy, sw, sh, 0, 0, cw, ch);
  const imageData = ctx.getImageData(0, 0, cw, ch);
  const res = jsQR(imageData.data, cw, ch, { inversionAttempts: "attemptBoth" });
  return res?.data || "";
};

const decodeQrFromImageFile = async (file: File): Promise<string> => {
  const url = URL.createObjectURL(file);
  try {
    const img = await new Promise<HTMLImageElement>((resolve, reject) => {
      const el = new Image();
      el.onload = () => resolve(el);
      el.onerror = () => reject(new Error("图片加载失败"));
      el.src = url;
    });

    // 1. 优先尝试浏览器原生 BarcodeDetector
    const BarcodeDetectorCtor = (window as any).BarcodeDetector;
    if (typeof BarcodeDetectorCtor === "function") {
      try {
        const detector = new BarcodeDetectorCtor({ formats: ["qr_code"] });
        const codes = await detector.detect(img);
        for (const c of codes || []) {
          if (c?.rawValue) return String(c.rawValue);
        }
      } catch {
        // 降级到 jsQR
      }
    }

    // 2. jsQR 全图 + 掌瓦海报常见二维码区域裁剪识别
    const w = img.naturalWidth || img.width;
    const h = img.naturalHeight || img.height;
    const regions: Array<[number, number, number, number]> = [
      [0, 0, w, h],
      [Math.floor(w * 0.5), Math.floor(h * 0.55), Math.ceil(w * 0.5), Math.ceil(h * 0.45)],
      [0, Math.floor(h * 0.55), Math.ceil(w * 0.5), Math.ceil(h * 0.45)],
      [0, Math.floor(h * 0.6), w, Math.ceil(h * 0.4)],
      [Math.floor(w * 0.2), Math.floor(h * 0.2), Math.ceil(w * 0.6), Math.ceil(h * 0.6)],
    ];
    for (const [sx, sy, sw, sh] of regions) {
      const data = scanCanvasRegion(img, sx, sy, sw, sh);
      if (data) return data;
    }
    return "";
  } finally {
    URL.revokeObjectURL(url);
  }
};

const handleShareImageFile = async (file: File) => {
  parsingImage.value = true;
  try {
    const qrText = await decodeQrFromImageFile(file);
    if (!qrText) {
      message.warning("未识别到二维码，请确认图片包含清晰的掌瓦主页二维码（可只截二维码区域重试）");
      return;
    }
    const uuid = extractUuidFromQrText(qrText);
    if (!uuid) {
      message.warning("识别到了二维码，但未找到掌瓦 UUID（JA-...），请确认是掌瓦个人主页分享图");
      return;
    }
    targetInput.value = uuid;
    message.success(`已识别 UUID：${uuid}，正在保存并同步...`);
    await saveTargetPlayer(false);
  } catch (err: any) {
    message.error(err?.message || "解析分享图失败");
  } finally {
    parsingImage.value = false;
  }
};

const triggerShareImageUpload = () => {
  qrFileInput.value?.click();
};

const handleShareImageChange = async (e: Event) => {
  const input = e.target as HTMLInputElement;
  const file = input.files?.[0];
  input.value = "";
  if (file) {
    await handleShareImageFile(file);
  }
};

const handleTargetPaste = async (e: ClipboardEvent) => {
  const items = e.clipboardData?.items;
  if (!items) return;
  for (const item of Array.from(items)) {
    if (item.type.startsWith("image/")) {
      const file = item.getAsFile();
      if (file) {
        e.preventDefault();
        await handleShareImageFile(file);
        return;
      }
    }
  }
};

const handleTargetDrop = async (e: DragEvent) => {
  isDraggingImage.value = false;
  const file = Array.from(e.dataTransfer?.files || []).find((f) =>
    f.type.startsWith("image/"),
  );
  if (file) {
    await handleShareImageFile(file);
  }
};

const saveTargetPlayer = async (clear = false) => {
  savingTarget.value = true;
  try {
    const payload = clear ? "" : targetInput.value.trim();
    const res = await fetch(`${baseUrl}/api/valorant/target`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      credentials: "include",
      body: JSON.stringify({ target: payload }),
    });
    const json = await res.json();
    if (json?.code === 200) {
      targetInput.value = json.data?.targetUuid || "";
      if (json.data?.card) {
        card.value = json.data.card;
      }
      message.success(json.msg || "目标玩家配置已保存");
      await fetchStatusAndCard();
    } else {
      message.error(json?.msg || "保存目标玩家失败");
    }
  } catch (err) {
    message.error("保存目标玩家请求失败");
  } finally {
    savingTarget.value = false;
  }
};

const startQrLogin = async () => {
  stopPoll();
  qrLoading.value = true;
  qrDataUrl.value = "";
  qrStatusText.value = "正在生成 QQ 登录二维码...";
  qrStatusType.value = "info";

  try {
    const res = await fetch(`${baseUrl}/api/valorant/qr/create`, {
      method: "POST",
      credentials: "include",
    });
    const json = await res.json();
    if (json?.code !== 200 || !json.data?.qrDataUrl) {
      throw new Error(json?.msg || "生成二维码失败");
    }
    qrDataUrl.value = json.data.qrDataUrl;
    qrStatusText.value = "请使用手机 QQ 扫描二维码";
    const sid = json.data.sid;

    pollTimer = setInterval(async () => {
      try {
        const pRes = await fetch(
          `${baseUrl}/api/valorant/qr/poll?sid=${encodeURIComponent(sid)}`,
          { credentials: "include" },
        );
        const pJson = await pRes.json();
        if (pJson?.code !== 200) return;
        const d = pJson.data;
        qrStatusText.value = d.message;

        if (d.status === "scanned") {
          qrStatusType.value = "warning";
        } else if (d.status === "success") {
          stopPoll();
          qrStatusType.value = "success";
          message.success("掌瓦 QQ 授权成功，段位数据已同步！");
          if (d.card) card.value = d.card;
          await fetchStatusAndCard();
        } else if (d.status === "expired" || d.status === "error") {
          stopPoll();
          qrStatusType.value = "error";
        }
      } catch {
        // ignore transient poll error
      }
    }, 2000);
  } catch (err: any) {
    qrStatusText.value = err?.message || "生成二维码失败";
    qrStatusType.value = "error";
    message.error(qrStatusText.value);
  } finally {
    qrLoading.value = false;
  }
};

onMounted(() => {
  fetchStatusAndCard();
});

onBeforeUnmount(() => {
  stopPoll();
});
</script>

<template>
  <div class="val-page">
    <!-- 顶部概览条 -->
    <header class="val-header">
      <div class="val-header-main">
        <div class="val-title-row">
          <h3 class="val-title">掌上无畏契约（国服）授权管理</h3>
          <span :class="['val-status-pill', `is-${authStateMeta.tone}`]">
            <CheckCircleFilled v-if="authStateMeta.tone === 'success'" />
            <ExclamationCircleFilled v-else-if="authStateMeta.tone === 'error'" />
            <MinusCircleFilled v-else />
            {{ authStateMeta.text }}
          </span>
        </div>
        <p class="val-subtitle">
          手机 QQ 扫码提供查询凭证（后端每 15 分钟自动续期）；可留空展示扫码本人，或配置目标玩家 UUID 展示他人公开段位。
        </p>
      </div>

      <div class="val-header-actions">
        <AButton type="primary" ghost :loading="syncing" @click="forceSyncCard">
          <template #icon><ReloadOutlined /></template>
          立即同步段位
        </AButton>
      </div>
    </header>

    <!-- 主体两栏布局 -->
    <div class="val-grid">
      <!-- 左侧：段位预览 + 目标玩家配置 -->
      <div class="val-col-main">
        <!-- 1. 玩家段位与缓存数据 -->
        <section class="val-panel">
          <div class="val-panel-head">
            <span class="val-panel-title">当前段位与缓存数据</span>
            <span v-if="card?.stale" class="val-stale-badge">缓存已过期</span>
          </div>

          <ASpin :spinning="statusLoading">
            <!-- 角色与段位 Hero -->
            <div class="val-hero">
              <div class="val-tier-badge">
                <img
                  v-if="card?.tierIcon"
                  :src="card.tierIcon"
                  :alt="card.tierName || '段位图标'"
                  class="val-tier-img"
                />
                <TrophyOutlined v-else class="val-tier-fallback" />
              </div>

              <div class="val-hero-info">
                <div class="val-role-row">
                  <span class="val-role-name">{{ card?.roleName || "暂未同步角色" }}</span>
                  <ATag
                    :color="authStatus?.targetUuid ? 'processing' : 'default'"
                    class="val-mode-tag"
                  >
                    {{ authStatus?.targetUuid ? "指定玩家" : "扫码本人" }}
                  </ATag>
                </div>
                <div class="val-tier-row">
                  <span class="val-tier-name">{{ card?.tierName || "暂无段位数据" }}</span>
                  <span v-if="card && card.rr !== null" class="val-rr-pill">
                    {{ card.rr }} RR
                  </span>
                </div>
              </div>
            </div>

            <!-- 赛季核心指标 -->
            <div class="val-stats-grid" :style="{ '--stat-cols': statItems.length }">
              <div v-for="stat in statItems" :key="stat.label" class="val-stat-tile">
                <span class="val-stat-label">{{ stat.label }}</span>
                <span class="val-stat-value">{{ stat.value }}</span>
              </div>
            </div>

            <!-- 同步与凭证元信息 -->
            <div class="val-meta-list">
              <div class="val-meta-item">
                <span class="val-meta-label">上次续期</span>
                <span class="val-meta-value">{{ formatUnix(authStatus?.authRefreshedAt || 0) }}</span>
              </div>
              <div class="val-meta-item">
                <span class="val-meta-label">数据更新</span>
                <span class="val-meta-value">{{ formatIso(card?.updatedAt || "") }}</span>
              </div>
              <div class="val-meta-item val-meta-item--full">
                <span class="val-meta-label">查询目标</span>
                <div class="val-meta-value val-target-val">
                  <template v-if="authStatus?.targetUuid">
                    <code class="val-uuid-code">{{ authStatus.targetUuid }}</code>
                    <ATooltip title="复制 UUID">
                      <button
                        type="button"
                        class="val-icon-btn"
                        @click="copyUuid(authStatus.targetUuid)"
                      >
                        <CopyOutlined />
                      </button>
                    </ATooltip>
                  </template>
                  <span v-else class="val-muted">当前扫码 QQ 本人</span>
                </div>
              </div>
              <div v-if="authStatus?.lastAuthError" class="val-meta-item val-meta-item--full">
                <span class="val-meta-label">最近异常</span>
                <span class="val-meta-value val-error-text">{{ authStatus.lastAuthError }}</span>
              </div>
            </div>
          </ASpin>
        </section>

        <!-- 2. 目标玩家配置 -->
        <section
          :class="['val-panel', { 'is-dragging': isDraggingImage }]"
          @paste="handleTargetPaste"
          @dragover.prevent="isDraggingImage = true"
          @dragleave.prevent="isDraggingImage = false"
          @drop.prevent="handleTargetDrop"
        >
          <div class="val-panel-head">
            <div class="val-panel-title-group">
              <span class="val-panel-title">目标玩家配置</span>
              <span class="val-optional-tag">可选</span>
            </div>
            <AButton
              v-if="authStatus?.targetUuid"
              size="small"
              type="text"
              danger
              :loading="savingTarget"
              @click="saveTargetPlayer(true)"
            >
              <template #icon><UndoOutlined /></template>
              恢复查本人
            </AButton>
          </div>

          <div class="val-target-form">
            <AInput
              v-model:value="targetInput"
              allow-clear
              class="val-uuid-input"
              placeholder="输入 JA- 开头的掌瓦 UUID，或粘贴/拖拽掌瓦分享图自动识别"
              @press-enter="saveTargetPlayer(false)"
            />
            <AButton type="primary" :loading="savingTarget" @click="saveTargetPlayer(false)">
              保存并同步
            </AButton>
          </div>

          <div class="val-upload-bar">
            <input
              ref="qrFileInput"
              type="file"
              accept="image/*"
              style="display: none"
              @change="handleShareImageChange"
            />
            <AButton size="small" :loading="parsingImage" @click="triggerShareImageUpload">
              <template #icon><UploadOutlined /></template>
              上传分享图识别
            </AButton>
            <span class="val-upload-hint">
              在掌瓦 App 分享目标玩家主页图片，点击上传、拖拽至此或按 <kbd>Ctrl/Cmd + V</kbd> 粘贴即可自动识别（需对方未隐藏战绩）
            </span>
          </div>
        </section>
      </div>

      <!-- 右侧：QQ 扫码授权 -->
      <aside class="val-col-side">
        <section class="val-panel val-qr-panel">
          <div class="val-panel-head">
            <span class="val-panel-title">QQ 扫码授权</span>
            <span class="val-panel-note">手机 QQ 扫一扫</span>
          </div>

          <div class="val-qr-body">
            <div :class="['val-qr-frame', { 'has-qr': Boolean(qrDataUrl) }]">
              <img v-if="qrDataUrl" :src="qrDataUrl" alt="QQ 扫码登录二维码" />
              <div v-else class="val-qr-empty">
                <QrcodeOutlined class="val-qr-empty-icon" />
                <span>点击下方按钮生成二维码</span>
              </div>
            </div>

            <AAlert
              v-if="qrStatusText"
              :type="qrStatusType"
              :message="qrStatusText"
              show-icon
              class="val-qr-alert"
            />

            <AButton
              type="primary"
              block
              size="large"
              :loading="qrLoading"
              class="val-qr-btn"
              @click="startQrLogin"
            >
              <template #icon><QrcodeOutlined /></template>
              {{ qrDataUrl ? "刷新 QQ 二维码" : "生成 QQ 扫码二维码" }}
            </AButton>

            <ol class="val-steps">
              <li>点击生成二维码，打开手机 QQ 扫一扫确认登录</li>
              <li>授权完成后后端每 15 分钟自动续期凭证</li>
              <li>段位与战绩数据将自动同步并缓存至站点展示</li>
            </ol>
          </div>
        </section>
      </aside>
    </div>
  </div>
</template>

<style scoped>
.val-page {
  width: 100%;
  max-width: 1120px;
  margin: 0 auto;
  padding: 4px 4px 16px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* 顶部概览条 */
.val-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  padding: 16px 20px;
  border-radius: 12px;
  background: linear-gradient(
    135deg,
    rgba(var(--themeColorRgb, 84, 91, 227), 0.08) 0%,
    rgba(var(--themeColorRgb, 84, 91, 227), 0.02) 100%
  );
  border: 1px solid rgba(var(--themeColorRgb, 84, 91, 227), 0.16);
}

.val-header-main {
  flex: 1;
  min-width: 260px;
}

.val-title-row {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.val-title {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: var(--color-text);
  line-height: 1.4;
}

.val-subtitle {
  margin: 6px 0 0;
  font-size: 13px;
  color: var(--color-text-secondary);
  line-height: 1.5;
}

.val-status-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 500;
  line-height: 20px;
  white-space: nowrap;
}

.val-status-pill.is-success {
  color: #16a34a;
  background: rgba(22, 163, 74, 0.1);
  border: 1px solid rgba(22, 163, 74, 0.24);
}

.val-status-pill.is-error {
  color: #dc2626;
  background: rgba(220, 38, 38, 0.1);
  border: 1px solid rgba(220, 38, 38, 0.24);
}

.val-status-pill.is-default {
  color: var(--color-text-secondary);
  background: var(--color-bg-light);
  border: 1px solid var(--color-border);
}

.val-header-actions {
  flex-shrink: 0;
}

/* 主体两栏 */
.val-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.55fr) minmax(300px, 1fr);
  gap: 16px;
  align-items: stretch;
}

.val-col-main {
  display: flex;
  flex-direction: column;
  gap: 16px;
  min-width: 0;
}

.val-col-side {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

/* 通用面板卡片 */
.val-panel {
  background: var(--color-bg);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  padding: 18px 20px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.val-panel.is-dragging {
  border-color: var(--themeColor);
  box-shadow: 0 0 0 3px rgba(var(--themeColorRgb, 84, 91, 227), 0.12);
}

.val-panel-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 16px;
}

.val-panel-title-group {
  display: flex;
  align-items: center;
  gap: 8px;
}

.val-panel-title {
  font-size: 14px;
  font-weight: 600;
  color: var(--color-text);
}

.val-panel-note {
  font-size: 12px;
  color: var(--color-text-secondary);
}

.val-optional-tag {
  font-size: 11px;
  padding: 1px 7px;
  border-radius: 999px;
  color: var(--color-text-secondary);
  background: var(--color-bg-light);
  border: 1px solid var(--color-border);
}

.val-stale-badge {
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 6px;
  color: #d97706;
  background: rgba(217, 119, 6, 0.1);
}

/* 角色段位 Hero */
.val-hero {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 16px;
  border-radius: 10px;
  background: var(--color-bg-light);
  margin-bottom: 14px;
}

.val-tier-badge {
  width: 52px;
  height: 52px;
  border-radius: 12px;
  background: var(--color-bg);
  border: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  overflow: hidden;
}

.val-tier-img {
  width: 40px;
  height: 40px;
  object-fit: contain;
}

.val-tier-fallback {
  font-size: 24px;
  color: var(--themeColor);
}

.val-hero-info {
  min-width: 0;
  flex: 1;
}

.val-role-row {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.val-role-name {
  font-size: 16px;
  font-weight: 600;
  color: var(--color-text);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.val-mode-tag {
  margin-inline-end: 0;
  border-radius: 6px;
  font-size: 11px;
  line-height: 18px;
}

.val-tier-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 4px;
}

.val-tier-name {
  font-size: 14px;
  font-weight: 600;
  color: var(--themeColor);
}

.val-rr-pill {
  font-size: 12px;
  font-weight: 600;
  padding: 1px 8px;
  border-radius: 999px;
  color: var(--themeColor);
  background: rgba(var(--themeColorRgb, 84, 91, 227), 0.1);
  font-variant-numeric: tabular-nums;
}

/* 指标卡片 */
.val-stats-grid {
  display: grid;
  grid-template-columns: repeat(var(--stat-cols, 3), minmax(0, 1fr));
  gap: 10px;
  margin-bottom: 14px;
}

.val-stat-tile {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 12px 14px;
  border-radius: 10px;
  background: var(--color-bg-light);
  border: 1px solid transparent;
}

.val-stat-label {
  font-size: 12px;
  color: var(--color-text-secondary);
}

.val-stat-value {
  font-size: 18px;
  font-weight: 700;
  color: var(--color-text);
  font-variant-numeric: tabular-nums;
  line-height: 1.25;
}

/* 元信息列表 */
.val-meta-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px 16px;
  padding-top: 12px;
  border-top: 1px dashed var(--color-border);
}

.val-meta-item {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
  font-size: 13px;
}

.val-meta-item--full {
  grid-column: 1 / -1;
}

.val-meta-label {
  flex-shrink: 0;
  white-space: nowrap;
  color: var(--color-text-secondary);
}

.val-meta-value {
  color: var(--color-text);
  font-variant-numeric: tabular-nums;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.val-target-val {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  max-width: 100%;
}

.val-uuid-code {
  display: inline-block;
  max-width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  padding: 2px 8px;
  border-radius: 6px;
  font-size: 12px;
  color: var(--themeColor);
  background: rgba(var(--themeColorRgb, 84, 91, 227), 0.08);
}

.val-icon-btn {
  border: none;
  background: transparent;
  padding: 2px 4px;
  cursor: pointer;
  color: var(--color-text-secondary);
  border-radius: 4px;
  display: inline-flex;
  align-items: center;
  flex-shrink: 0;
  transition: color 0.15s ease, background 0.15s ease;
}

.val-icon-btn:hover {
  color: var(--themeColor);
  background: var(--color-bg-light);
}

.val-muted {
  color: var(--color-text-secondary);
}

.val-error-text {
  color: #dc2626;
  white-space: normal;
  word-break: break-word;
}

/* 目标玩家配置 */
.val-target-form {
  display: flex;
  align-items: center;
  gap: 10px;
}

.val-uuid-input {
  flex: 1;
  min-width: 0;
}

.val-upload-bar {
  margin-top: 12px;
  padding: 10px 12px;
  border-radius: 8px;
  background: var(--color-bg-light);
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.val-upload-hint {
  flex: 1;
  min-width: 220px;
  font-size: 12px;
  color: var(--color-text-secondary);
  line-height: 1.5;
}

.val-upload-hint kbd {
  padding: 1px 5px;
  border-radius: 4px;
  font-size: 11px;
  background: var(--color-bg);
  border: 1px solid var(--color-border);
  color: var(--color-text);
}

/* 右侧扫码面板 */
.val-qr-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.val-qr-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 14px;
}

.val-qr-frame {
  width: 212px;
  height: 212px;
  padding: 10px;
  border-radius: 14px;
  border: 1.5px dashed var(--color-border);
  background: var(--color-bg-light);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  transition: border-color 0.2s ease, background 0.2s ease;
}

.val-qr-frame.has-qr {
  border-style: solid;
  border-color: rgba(var(--themeColorRgb, 84, 91, 227), 0.3);
  background: #ffffff;
}

.val-qr-frame img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  border-radius: 6px;
}

.val-qr-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  color: var(--color-text-secondary);
  font-size: 12px;
  text-align: center;
  padding: 0 12px;
}

.val-qr-empty-icon {
  font-size: 38px;
  opacity: 0.35;
}

.val-qr-alert {
  width: 100%;
  max-width: 280px;
}

.val-qr-btn {
  max-width: 240px;
  border-radius: 8px;
  font-weight: 500;
}

.val-steps {
  margin: 4px 0 0;
  padding: 12px 14px 12px 28px;
  width: 100%;
  border-radius: 10px;
  background: var(--color-bg-light);
  font-size: 12px;
  color: var(--color-text-secondary);
  line-height: 1.7;
}

/* 响应式 */
@media screen and (max-width: 960px) {
  .val-grid {
    grid-template-columns: 1fr;
  }

  .val-meta-list {
    grid-template-columns: 1fr;
  }
}

@media screen and (max-width: 576px) {
  .val-header {
    padding: 14px;
  }

  .val-panel {
    padding: 14px;
  }

  .val-target-form {
    flex-direction: column;
    align-items: stretch;
  }

  .val-stats-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
