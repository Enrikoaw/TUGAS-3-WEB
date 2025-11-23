<template>
  <header>
    <div class="logo">
      <img src="logo.png" alt="Logo SITTA" />
      <h1 v-text="'SITTA - Sistem Informasi Terpadu Toko Bahan Ajar'"></h1>
    </div>
    <nav>
      <input
        v-model="localQuery"
        type="text"
        placeholder="Cari buku berdasarkan judul atau kode..."
        @keyup.enter="emitSearch"
      />
      <button @click="emitSearch">Cari</button>
    </nav>
  </header>
</template>

<script>
export default {
  name: 'AppHeader',
  data() {
    return {
      localQuery: '',
    };
  },
  methods: {
    emitSearch() {
      this.$emit('search', this.localQuery);
    },
  },
};
</script>

<style scoped>
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background-color: #ffffff;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1); /* Bayangan halus */
  border-radius: 8px;
  margin-bottom: 20px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 15px;
}

.logo img {
  width: 50px;
  height: auto;
}

.logo h1 {
  font-size: 1.2rem;
  color: #2c3e50;
  margin: 0;
  font-weight: 700;
}

nav {
  display: flex;
  gap: 10px;
}

nav input {
  padding: 10px 15px;
  border: 1px solid #ddd;
  border-radius: 25px;
  width: 250px;
  transition: all 0.3s ease;
  outline: none;
}

nav input:focus {
  border-color: #3498db;
  box-shadow: 0 0 5px rgba(52, 152, 219, 0.3);
}

nav button {
  padding: 10px 20px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.3s;
}

nav button:hover {
  background-color: #2980b9;
}
</style>