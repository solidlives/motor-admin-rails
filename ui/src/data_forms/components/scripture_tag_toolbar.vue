<template>
  <div class="scripture-tag-toolbar">
    <p class="scripture-tag-help">
      Insert a scripture tag like <code>[[verse John 3:10-16]]</code>
      (or <code>[[verse John 3:16 | KJV]]</code> to pin a version) on its own line in the content.
      Members will see the full passage text there. The tag itself stays in the editor —
      the verse text is filled in automatically in the app.
    </p>
    <div class="scripture-tag-actions">
      <VButton
        size="small"
        icon="ios-book-outline"
        @click="openBuilder"
      >
        Build a tag
      </VButton>
    </div>
  </div>
</template>

<script>
import ScriptureTagBuilder from './scripture_tag_builder'

export default {
  name: 'ScriptureTagToolbar',
  props: {
    content: {
      type: String,
      required: false,
      default: ''
    },
    formData: {
      type: Object,
      required: false,
      default: null
    }
  },
  emits: ['insert'],
  computed: {
    sectionableParams () {
      return {
        sectionable_type: this.formData?.sectionable_type,
        sectionable_id: this.formData?.sectionable_id
      }
    }
  },
  methods: {
    openBuilder () {
      this.$Modal.open(ScriptureTagBuilder, {
        sectionableParams: this.sectionableParams,
        onInsert: (tag) => {
          this.$emit('insert', tag)
          this.$Modal.remove()
        }
      }, {
        title: 'Build a scripture tag',
        closable: true
      })
    }
  }
}
</script>

<style lang="scss" scoped>
.scripture-tag-toolbar {
  margin-top: 6px;
  line-height: 1.5;
}

.scripture-tag-help {
  color: #808695;
  font-size: 12px;
  margin-bottom: 6px;
}

.scripture-tag-actions {
  display: flex;
  gap: 8px;
}
</style>
