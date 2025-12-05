<template>
  <article class="card" :class="{ bookmarked: bookmarked }">
    <div class="image-wrapper">
      <img :src="property.image" :alt="property.title" />
      <div v-if="!property.available" class="ribbon">Not Available</div>
      <button class="bookmark" @click="toggleBookmark">
        <span v-if="bookmarked">★</span>
        <span v-else>☆</span>
      </button>
    </div>

    <div class="body">
      <h3>{{ property.title }}</h3>
      <p class="meta">{{ property.location }} • {{ property.type }}</p>
      <p class="price">R {{ formattedPrice }}</p>
      <div class="actions">
        <button @click="$emit('contact', property)">Contact Agent</button>
        <small v-if="!property.available" class="note">Currently unavailable</small>
      </div>
    </div>
  </article>
</template>

<script>
export default {
  name: 'PropertyCard',
  props: {
    property: { type: Object, required: true },
    bookmarks: { type: Array, default: () => [] }
  },
  computed: {
    formattedPrice() {
      return this.property.price.toLocaleString()
    },
    bookmarked() {
      return this.bookmarks.includes(this.property.id)
    }
  },
  methods: {
    toggleBookmark() {
      this.$emit('toggle-bookmark', this.property.id)
    }
  }
}
</script>

<style scoped>
.card {
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 6px 16px rgba(10,10,10,0.06);
  background: #fff;
  display: flex;
  flex-direction: column;
}
.image-wrapper {
  position: relative;
  height: 160px;
  overflow: hidden;
}
.image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.ribbon {
  position: absolute;
  left: 8px;
  top: 8px;
  background: #ff5a5f;
  color: #fff;
  padding: 6px 10px;
  border-radius: 6px;
  font-weight: 600;
}
.bookmark {
  position: absolute;
  right: 8px;
  top: 8px;
  background: rgba(255,255,255,0.85);
  border-radius: 6px;
  padding: 6px;
  border: none;
  cursor: pointer;
}
.body {
  padding: 12px;
}
.meta {
  color: #555;
  font-size: 0.9rem;
}
.price {
  font-weight: 700;
  margin-top: 8px;
}
.actions {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 10px;
}
.actions button {
  padding: 8px 10px;
  border-radius: 8px;
  border: 1px solid #ddd;
  background: transparent;
  cursor: pointer;
}
.note {
  color: #b00;
  font-size: 0.85rem;
}
.bookmarked {
  border: 2px solid #ffbf00;
  box-shadow: 0 8px 20px rgba(255,191,0,0.4);
}

</style>
