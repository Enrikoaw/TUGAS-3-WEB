<template>
  <div class="book-item" v-show="book.stok >= 0">
    <img :src="imageSrc" alt="Gambar Buku" />
    <h3 v-text="book.judul"></h3>
    <p>Kode: <span v-text="book.kode"></span></p>
    <p>Harga: <span v-text="formatRupiah(book.harga)"></span></p>
    <p>
      Stok:
      <span v-if="book.stok > 5" v-text="'Tersedia'"></span>
      <span v-else-if="book.stok > 0" v-text="'Menipis'"></span>
      <span v-else v-text="'Habis'"></span>
    </p>
    <button @click="addToCart" :disabled="book.stok === 0">Tambah ke Keranjang</button>
  </div>
</template>

<script>
export default {
  name: 'BookItem',
  props: {
    book: {
      type: Object,
      required: true,
    },
  },
  data() {
    return {
      placeholderImage: 'https://via.placeholder.com/150x200?text=Buku',
    };
  },
  computed: {
    imageSrc() {
      // Use book.gambar if defined, else fallback to placeholderImage
      // Convert the path to lowercase to fix case sensitivity issue
      if (this.book.gambar) {
        return this.book.gambar.toLowerCase();
      }
      return this.placeholderImage;
    }
  },
  methods: {
    addToCart() {
      this.$emit('add-to-cart', this.book.id);
    },
    formatRupiah(value) {
      return 'Rp ' + value.toLocaleString('id-ID');
    },
  },
};
</script>
<style scoped>
.book-item {
  background: white;
  border: 1px solid #eee;
  border-radius: 12px;
  padding: 15px;
  text-align: center;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%; /* Agar tinggi semua kartu sama */
}

/* Efek Hover: Kartu sedikit naik dan bayangan menebal */
.book-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
  border-color: #3498db;
}

.book-item img {
  width: 100%;
  height: 180px;
  object-fit: contain; /* Gambar tidak gepeng */
  border-radius: 8px;
  margin-bottom: 10px;
}

.book-item h3 {
  font-size: 1.1rem;
  margin: 10px 0;
  color: #34495e;
  min-height: 40px; /* Menjaga kerataan judul panjang */
}

.book-item p {
  margin: 5px 0;
  font-size: 0.9rem;
  color: #7f8c8d;
}

/* Styling Status Stok dengan warna dinamis */
.book-item p span {
  font-weight: bold;
}


button {
  margin-top: 15px;
  width: 100%;
  padding: 10px;
  background-color: #F875AA;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.2s;
}

button:hover {
  background-color: #E8D1C5;
  color : #5A0E24;
}

button:disabled {
  background-color: #bdc3c7;
  cursor: not-allowed;
}
</style>
