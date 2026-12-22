<template>
    <div class="flex flex-col items-center justify-center h-[calc(100vh-9rem)]">
        <img class="w-48" src="/img/winboat_logo.svg" alt="WinBoat 标志" />
        <h2 class="mb-0">WinBoat</h2>
        <p class="text-sm text-gray-500">Windows 企鹅专属</p>
        <p class="text-gray-400 !mt-4">WinBoat 测试版 v{{ appVer }} {{ isDev ? "开发版" : "正式版" }}</p>
        <div></div>
        <p class="text-gray-400 !mt-16">
            WinBoat 是
            <a @click="openAnchorLink" href="https://github.com/TibixDev/WinBoat">开源软件</a>
        </p>
        <p class="text-gray-400 !mt-0">Copyright (c) 2026 TibixDev</p>
        <p class="text-sm text-gray-500 text-center !mt-16 w-[40vw]">
            WinBoat 与 Microsoft Corporation 没有关联，也没有获得其认可或赞助。"Windows" 是 Microsoft Corporation 的注册商标，所有相关资产（图标、徽标等）均归 Microsoft 所有。
        </p>
    </div>
</template>

<script setup lang="ts">
import { openAnchorLink } from "../utils/openLink";
const appVer = import.meta.env.VITE_APP_VERSION;
const isDev = import.meta.env.DEV;
</script>
