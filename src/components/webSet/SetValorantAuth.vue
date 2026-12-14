<script setup lang="ts">
import { message } from "ant-design-vue";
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

const authStatus = ref<AuthStatus | null>(null);
const card = ref<ValorantCard | null>(null);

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
  <div class="valorant-auth-wrap">
    <AAlert
      type="info"
      show-icon
      message="掌上无畏契约（国服）QQ 扫码授权 & 目标玩家配置"
      description="用你自己的手机 QQ 扫码即可提供查询凭证（后端每 15 分钟自动续期）。如果要展示朋友或借用账号的段位，在下方填入目标玩家的掌瓦主页分享链接或 UUID（需对方未隐藏战绩），留空则默认展示当前扫码 QQ 本人。"
      style="margin-bottom: 16px"
    />

    <ACard title="目标玩家配置（可选）" size="small" style="margin-bottom: 16px" @paste="handleTargetPaste">
      <div class="target-row">
        <AInput
          v-model:value="targetInput"
          allow-clear
          placeholder="上传/粘贴掌瓦分享图自动识别，或直接填 JA- 开头的 UUID（留空查当前扫码 QQ 本人）"
          @press-enter="saveTargetPlayer(false)"
        />
        <input
          ref="qrFileInput"
          type="file"
          accept="image/*"
          style="display: none"
          @change="handleShareImageChange"
        />
        <AButton :loading="parsingImage" @click="triggerShareImageUpload">
          上传分享图识别
        </AButton>
        <AButton type="primary" :loading="savingTarget" @click="saveTargetPlayer(false)">
          保存并同步
        </AButton>
        <AButton
          v-if="authStatus?.targetUuid"
          :loading="savingTarget"
          @click="saveTargetPlayer(true)"
        >
          恢复查本人
        </AButton>
      </div>
      <div class="target-tip">
        获取方式：在掌瓦 App 打开目标玩家主页 → 点击分享保存图片（或截图二维码），点「上传分享图识别」或在输入框直接 Ctrl/Cmd+V 粘贴图片即可自动提取 UUID 并同步。
      </div>
    </ACard>

    <ARow :gutter="16">
      <!-- 左侧：授权状态与当前段位预览 -->
      <ACol :xs="24" :md="12">
        <ACard title="授权状态与缓存数据" :loading="statusLoading" size="small">
          <template #extra>
            <AButton size="small" :loading="syncing" @click="forceSyncCard">
              立即同步段位
            </AButton>
          </template>

          <ADescriptions :column="1" bordered size="small">
            <ADescriptionsItem label="授权状态">
              <ATag v-if="authStatus?.authorized && !authStatus?.needsRelogin" color="success">
                已授权（自动续期中）
              </ATag>
              <ATag v-else-if="authStatus?.needsRelogin" color="error">
                凭证已失效，请重新扫码
              </ATag>
              <ATag v-else color="default">未授权</ATag>
            </ADescriptionsItem>
            <ADescriptionsItem label="上次续期">
              {{ formatUnix(authStatus?.authRefreshedAt || 0) }}
            </ADescriptionsItem>
            <ADescriptionsItem label="查询目标">
              <ATag v-if="authStatus?.targetUuid" color="blue">
                指定玩家（{{ authStatus.targetUuid }}）
              </ATag>
              <ATag v-else color="default">当前扫码 QQ 本人</ATag>
            </ADescriptionsItem>
            <ADescriptionsItem label="游戏角色">
              {{ card?.roleName || "-" }}
            </ADescriptionsItem>
            <ADescriptionsItem label="当前段位">
              <span v-if="card">
                {{ card.tierName }}
                <span v-if="card.rr !== null">（{{ card.rr }} RR）</span>
              </span>
              <span v-else>-</span>
            </ADescriptionsItem>
            <ADescriptionsItem label="赛季数据">
              <span v-if="card">
                KDA {{ card.kda }} · 胜率 {{ card.winRate }} · 爆头率 {{ card.headshotRate }}
              </span>
              <span v-else>-</span>
            </ADescriptionsItem>
            <ADescriptionsItem label="数据更新时间">
              {{ formatIso(card?.updatedAt || "") }}
            </ADescriptionsItem>
          </ADescriptions>
        </ACard>
      </ACol>

      <!-- 右侧：QQ 扫码区 -->
      <ACol :xs="24" :md="12">
        <ACard title="QQ 扫码授权" size="small">
          <div class="qr-panel">
            <div class="qr-box">
              <img v-if="qrDataUrl" :src="qrDataUrl" alt="QQ 扫码登录二维码" />
              <span v-else class="qr-placeholder">点击下方按钮生成二维码</span>
            </div>

            <AAlert
              v-if="qrStatusText"
              :type="qrStatusType"
              :message="qrStatusText"
              show-icon
              style="width: 100%; max-width: 280px"
            />

            <AButton type="primary" :loading="qrLoading" @click="startQrLogin">
              {{ qrDataUrl ? "刷新 QQ 二维码" : "生成 QQ 扫码二维码" }}
            </AButton>
          </div>
        </ACard>
      </ACol>
    </ARow>
  </div>
</template>

<style scoped>
.valorant-auth-wrap {
  max-width: 960px;
  margin: 0 auto;
  padding: 8px 0 24px;
}

.target-row {
  display: flex;
  gap: 8px;
  align-items: center;
}

.target-tip {
  margin-top: 8px;
  font-size: 12px;
  color: #8c8c8c;
}

.qr-panel {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
  padding: 8px 0;
}

.qr-box {
  width: 200px;
  height: 200px;
  border-radius: 12px;
  border: 1px dashed #d9d9d9;
  background: #fafafa;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.qr-box img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.qr-placeholder {
  font-size: 12px;
  color: #999;
}
</style>
