<template>
  <div id="app">
    <HeaderBar 
      :total="filteredProperties.length"
      @update:search="updateSearch"
      @update:sort="updateSort"
      @reset-filters="resetFilters"
      @clear-bookmarks="clearBookmarks"
      @update:min-price="updateMinPrice"
      @update:max-price="updateMaxPrice"
    />

    <main class="grid">
      <PropertyCard
        v-for="prop in sortedProperties"
        :key="prop.id"
        :property="prop"
        :bookmarks="bookmarks"
        @toggle-bookmark="toggleBookmark"
        @contact="contactAgent"
      />
    </main>
  </div>
</template>

<script>
import HeaderBar from './components/HeaderBar.vue'
import PropertyCard from './components/PropertyCard.vue'
import properties from './data/properties.js'

export default {
  name: 'App',
  components: { HeaderBar, PropertyCard },
  data() {
    return {
      properties,
      searchQuery: '',
      sortOrder: 'asc',
      bookmarks: JSON.parse(localStorage.getItem('bookmarks') || '[]'),
      minPrice: null,
      maxPrice: null,


    }
  },
  computed: {
    filteredProperties() {
      const q = this.searchQuery.toLowerCase()
      return this.properties.filter(p => {
        const matchesSearch = p.title.toLowerCase().includes(q) || p.location.toLowerCase().includes(q)
        const matchesMin = this.minPrice ? p.price >= this.minPrice : true
        const matchesMax = this.maxPrice ? p.price <= this.maxPrice : true
        return matchesSearch && matchesMin && matchesMax
      })
    },
    sortedProperties() {
      return [...this.filteredProperties].sort((a, b) => {
        return this.sortOrder === 'asc' ? a.price - b.price : b.price - a.price
      })
    }
  },
  methods: {
    updateSearch(value) {
      this.searchQuery = value
    },
    updateSort(value) {
      this.sortOrder = value
    },
    resetFilters() {
      this.searchQuery = ''
      this.sortOrder = 'asc'
    },
    toggleBookmark(id) {
      if (this.bookmarks.includes(id)) {
        this.bookmarks = this.bookmarks.filter(b => b !== id)
      } else {
        this.bookmarks.push(id)
      }
      localStorage.setItem('bookmarks', JSON.stringify(this.bookmarks))
    },
    contactAgent(property) {
      alert(`Contact agent for: ${property.title}`)
    },
    clearBookmarks() {
     this.bookmarks = []
    localStorage.removeItem('bookmarks')
   },
   updateMinPrice(value) { this.minPrice = value },
  updateMaxPrice(value) { this.maxPrice = value },

  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  padding: 20px;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill,minmax(250px,1fr));
  gap: 20px;
  margin-top: 20px;
}
</style>
