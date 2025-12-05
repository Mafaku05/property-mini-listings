<template>
  <header class="header">
    <div class="brand">Homes & Beyond</div>
    <div class="controls">
      <label class="search">
        <input v-model="search" placeholder="Search by title or location..." />
      </label>

      <select v-model="sortOrder" aria-label="Sort by price">
        <option value="asc">Price: Low → High</option>
        <option value="desc">Price: High → Low</option>
      </select>
      <label>
  Min Price:
  <input type="number" v-model.number="minPrice" placeholder="0" />
</label>
<label>
  Max Price:
  <input type="number" v-model.number="maxPrice" placeholder="5000" />
</label>

      <button class="reset" @click="$emit('reset-filters')">Reset</button>
      <button class="clear-bookmarks" @click="$emit('clear-bookmarks')">Clear Bookmarks</button>
    </div>

    <div class="meta">
      <div>{{ total }} properties</div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'HeaderBar',
  props: {
    total: { type: Number, required: true }
  },
  emits: ['update:search', 'update:sort', 'reset-filters'],
  data() {
    return {
      search: '',
      sortOrder: 'asc',
      minPrice: null,
      maxPrice: null
    }
  },
  watch: {
    search(value) { this.$emit('update:search', value)},
    sortOrder(value) { this.$emit('update:sort', value) },
    minPrice(value) { this.$emit('update:min-price', value) },
    maxPrice(value) { this.$emit('update:max-price', value) }
  }
}
</script>

<style scoped>
.header {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 16px;
  background: linear-gradient(90deg,#ffffff,#f7fafc);
}
.brand { font-weight: 700; font-size: 1.3rem; }
.controls { display: flex; gap: 8px; align-items: center; }
.controls input { padding: 8px; border-radius: 6px; border: 1px solid #ddd; }
.controls select { padding: 8px; border-radius: 6px; }
.meta { margin-top: 6px; color: #555; }
.reset { padding: 8px; border-radius: 6px; border: 1px solid #ddd; background: transparent; cursor: pointer; }
.clear-bookmarks {
  padding: 8px;
  border-radius: 6px;
  border: 1px solid #ddd;
  background: #ff5a5f;
  color: #fff;
  cursor: pointer;
}
</style>
