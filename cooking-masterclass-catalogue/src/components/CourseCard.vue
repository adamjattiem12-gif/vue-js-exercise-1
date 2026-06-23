<script>
export default {
  name: 'CourseCard',

  props: {
    course:  { type: Object,  required: true },
    isSaved: { type: Boolean, default: false }
  },

  emits: ['save'],

  methods: {
    handleSave() {
      this.$emit('save', this.course.id)
    }
  }
}
</script>

<template>
  <div class="course-card" :class="{ 'sold-out': !course.available }">

    <!-- Title and level badge -->
    <div class="card-top">
      <h3 class="course-title">{{ course.title }}</h3>
      <span class="level-badge" :class="course.level">{{ course.level }}</span>
    </div>

    <!-- Chef -->
    <p class="chef-name">👨‍🍳 {{ course.chef }}</p>

    <!-- Price -->
    <p class="course-price">R {{ course.price }}</p>

    <!-- Availability -->
    <p class="availability" :class="course.available ? 'available' : 'sold-out'">
      {{ course.available ? '✅ Available' : '❌ Sold Out' }}
    </p>

    <!-- Save to wishlist button -->
    <button
      class="save-btn"
      :class="{ saved: isSaved }"
      :disabled="!course.available"
      @click="handleSave"
    >
      {{ isSaved ? '♥ Saved to Wishlist' : '♡ Save to Wishlist' }}
    </button>

  </div>
</template>
