<script setup lang="ts">
import { addSystemConfig, getSystemConfig, updateSystemConfig } from "@/api/system";
import SetLoadGif from "@/components/webSet/SetLoadGif.vue";
import { WebSystemType } from "@/typings/WebSetType";
import { message } from "ant-design-vue";
import SetSystem from "@/components/webSet/SetSystem.vue";
import SetAiKey from "@/components/webSet/SetAiKey.vue";
import SetFooterOrAi from "@/components/webSet/SetFooterOrAi.vue";
import SetValorantAuth from "@/components/webSet/SetValorantAuth.vue";

const activeKey = useStorage("activeKey", "1");

const { data } = await getSystemConfig();
const result: WebSystemType[] = data;

const updateSystemData = async (item) => {
  try {
    const { config_id, ...arg } = item;
    let result;
    if (config_id && config_id !== 0) {
      result = await updateSystemConfig(item);
    } else {
      result = await addSystemConfig(arg);
    }
    message.success(result.data);
  } catch (err) {
    console.error("Error updating system data:", err);
    message.error("更新系统数据时出错");
  }
};
</script>

<template>
  <ACard class="webset-card">
    <ATabs v-model:activeKey="activeKey" :tab-position="'top'" centered>
      <ATab-pane key="1" tab="图片懒加载设置">
        <section class="webSetItem">
          <SetLoadGif :result="result" @updateSystemData="updateSystemData" />
        </section>
      </ATab-pane>
      <ATab-pane key="2" tab="系统变量设置">
        <section class="webSetItem">
          <SetSystem :result="result" @updateSystemData="updateSystemData" />
        </section>
      </ATab-pane>
      <ATab-pane key="3" tab="Ai密钥配置">
        <section class="webSetItem">
          <SetAiKey :result="result" />
        </section>
      </ATab-pane>
      <ATab-pane key="4" tab="页脚内容设置">
        <section class="webSetItem">
          <SetFooterOrAi />
        </section>
      </ATab-pane>
      <ATab-pane key="5" tab="无畏契约掌瓦授权">
        <section class="webSetItem">
          <SetValorantAuth />
        </section>
      </ATab-pane>
    </ATabs>
  </ACard>
</template>

<style scoped>
.webset-card {
  min-height: 100%;
  display: flex;
  flex-direction: column;
}

:deep(.ant-card-body) {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 16px 24px 24px;
}

:deep(.ant-tabs) {
  flex: 1;
  display: flex;
  flex-direction: column;
}

:deep(.ant-tabs-content-holder) {
  flex: 1;
  display: flex;
  flex-direction: column;
}

:deep(.ant-tabs-content) {
  flex: 1;
}

:deep(.ant-tabs-tabpane) {
  height: 100%;
}

.webSetItem {
  height: 100%;
}
</style>
