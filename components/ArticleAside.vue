<script setup lang="ts">
import type { Collections } from '@nuxt/content';
import TableOfContents from './TableOfContents.vue';

const props = defineProps<{ article: Collections['pages'] }>();
</script>

<style scoped lang="scss">
aside {
  float: right;
  width: 300px;
  margin-left: 10px;
  flex-shrink: 0;

  @media screen and (max-width: 768px) {
    float: unset;
    width: unset;
    margin: 10px 0;
    flex-shrink: 1;
  }
}

.aside-item {
  border-radius: 8px;
  padding: 5px;
  margin-bottom: 10px;

  &.sticky {
    position: sticky;
    top: 10px;
    max-height: calc(100vh - 20px);
    overflow: auto;

    @media screen and (max-width: 768px) {
      max-height: unset;
    }
  }

  @include useTheme using ($map) {
    background: map.get($map, asideBackground);
  }
}

.metadata-line {
  margin-left: 1em;
  opacity: 0.9;
}
</style>

<template>
  <aside>
    <div class="aside-item">
      <h2>文章信息</h2>
      <div class="metadata-line">
        <Icon name="fa6-regular:calendar-days" />发布日期：{{
          props.article.date.replace(/\/0/g, '/')
        }}
      </div>
      <div class="metadata-line">
        <template v-for="(tag, idx) in props.article.tags" :key="idx"
          ><Tag :type="tag[0]" :text="tag[1]" />&nbsp;</template
        >
      </div>
    </div>
    <div class="aside-item" v-if="props.article.links.length > 0">
      <h2>相关链接</h2>
      <ul>
        <li v-for="link in props.article.links">
          <a :href="link[0]">{{ link[1] }}</a>
        </li>
      </ul>
    </div>
    <div class="aside-item" v-if="props.article.downloads.length > 0">
      <h2>快捷下载</h2>
      <ul>
        <li v-for="download in props.article.downloads">
          <a
            download
            :href="download[0]"
            :title="`将下载为：${download[0].split('/').pop()}`"
            >{{ download[1] }}</a
          >
        </li>
      </ul>
    </div>
    <div class="aside-item sticky" v-if="props.article.body?.toc?.links.length">
      <h2>目录</h2>
      <TableOfContents :article="props.article" />
    </div>
  </aside>
</template>
