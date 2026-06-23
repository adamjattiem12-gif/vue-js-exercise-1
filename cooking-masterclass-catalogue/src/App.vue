<script>
import CourseCard from './components/CourseCard.vue'

export default {
  name: 'App',

  components: { CourseCard },

  data() {
    return {
      wishlist: [],

      courses: [
        { id: 1, title: 'Handmade Pasta Mastery',        chef: 'Chef Elena Russo',    price: 149, level: 'Beginner',     available: true  },
        { id: 2, title: 'The Art of French Sauces',       chef: 'Chef Pierre Duval',   price: 249, level: 'Advanced',     available: true  },
        { id: 3, title: 'Japanese Knife Techniques',      chef: 'Chef Kenji Mori',     price: 199, level: 'Intermediate', available: false },
        { id: 4, title: 'Farm-to-Table Sourdough',        chef: 'Chef Amara Okafor',   price: 129, level: 'Beginner',     available: true  },
        { id: 5, title: 'Advanced Pastry & Plating',      chef: 'Chef Isabelle Morel', price: 299, level: 'Advanced',     available: true  },
        { id: 6, title: 'Spice Blending & Indian Cuisine',chef: 'Chef Priya Sharma',   price: 179, level: 'Intermediate', available: false },
        { id: 7, title: 'Vegan Fermentation Lab',         chef: 'Chef Noa Klein',      price: 159, level: 'Beginner',     available: true  },
        { id: 8, title: 'Whole Animal Butchery',          chef: 'Chef Marco Fiore',    price: 349, level: 'Advanced',     available: true  },
        { id: 9, title: 'Spanish Tapas & Wine Pairing',  chef: 'Chef Lucia Vega',     price: 219, level: 'Intermediate', available: true  },
      ]
    }
  },

  computed: {
    wishlistCount() {
      return this.wishlist.length
    }
  },

  methods: {
    toggleWishlist(courseId) {
      const index = this.wishlist.indexOf(courseId)
      if (index === -1) {
        this.wishlist.push(courseId)
      } else {
        this.wishlist.splice(index, 1)
      }
    },

    isSaved(courseId) {
      return this.wishlist.includes(courseId)
    }
  }
}
</script>

<template>
  <!-- Header with wishlist count -->
  <header class="site-header">
    <h1>🍳 Cooking Masterclass</h1>
    <div class="wishlist-count">
      ♡ Wishlist: {{ wishlistCount }}
    </div>
  </header>

  <!-- Course catalogue -->
  <main class="main-content">
    <h2>Available Courses</h2>

    <div class="course-grid">
      <CourseCard
        v-for="course in courses"
        :key="course.id"
        :course="course"
        :is-saved="isSaved(course.id)"
        @save="toggleWishlist"
      />
    </div>
  </main>
</template>
