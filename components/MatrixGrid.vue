<template>
  <section class="matrix_block mt--4 mb--4">
    <h2 class="section_heading fs--large" v-html="block.relatedPagesTitle"></h2>

    <GridThumbs :size="block.relatedPagesSize" :posts="visiblePosts" />

    <div class="section_inset fs--regular">
      <p v-if="hasMore" class="fs--regular center caps no-print">
        <button class="btn--full" @click="showAll = true">View More</button>
      </p>
    </div>
  </section>
</template>

<script>
const INITIAL_COUNT = 12;

export default {
  props: {
    block: Object,
  },
  data() {
    return {
      showAll: false,
    };
  },
  computed: {
    posts() {
      if (this.block.__typename.includes("Announcement")) {
        return this.block.relatedAnnouncements || [];
      }

      return this.block.relatedPages || [];
    },
    hasMore() {
      return !this.showAll && this.posts.length > INITIAL_COUNT;
    },
    visiblePosts() {
      return this.showAll ? this.posts : this.posts.slice(0, INITIAL_COUNT);
    },
  },
};
</script>
