<template>
  <div id="app">
    <AppHeader @search="handleSearch" />

    <div class="main-content">
      
      <BookList 
        :books="filteredBooks" 
        @add-to-cart="addToCart" 
      />

      <AppCart 
        :cart="cart" 
        @remove-item="removeFromCart"
        @checkout="handleCheckout"
      />
      
    </div>

    <!-- Footer ditambahkan di sini -->
    <footer>
      <p>&copy; 2025 ENRIKO ATTILA WAHYU - UNIVERSITAS TERBUKA</p>
    </footer>
  </div>
</template>

<script>
import AppHeader from './components/Header.vue';
import BookList from './components/BookList.vue';
import AppCart from './components/Cart.vue'; 

export default {
  name: 'App',
  components: {
    AppHeader,
    BookList,
    AppCart
  },
  data() {
    return {
      searchQuery: '',
      cart: [], 
      books: [
        { id: 1, kode: 'MKDU4110', judul: 'Buku Matematika Dasar', harga: 50000, stok: 10, gambar: '/Asset/mtk1.jpg' },
        { id: 2, kode: 'BING4111', judul: 'Buku Bahasa Inggris', harga: 45000, stok: 5, gambar: '/Asset/ingris.jpg' },
        { id: 3, kode: 'FISI4112', judul: 'Buku Fisika Dasar', harga: 60000, stok: 0, gambar: '/Asset/fisika.jpg' },
        { id: 4, kode: 'KIMIA4113', judul: 'Buku Kimia Organik', harga: 55000, stok: 2, gambar: '/Asset/kimia.jpg' },
        { id: 5, kode: 'BIO4114', judul: 'Buku Biologi', harga: 48000, stok: 8, gambar: '/Asset/biologi.jpg' },
        { id: 6, kode: 'HKUM4201', judul: 'Hukum Perdata', harga: 55000, stok: 15, gambar: '/Asset/Hukumper.png' },
        { id: 7, kode: 'EKSI4205', judul: 'Bank & Lembaga Keuangan', harga: 62000, stok: 3, gambar: '/Asset/bank.jpg' },
        { id: 8, kode: 'SKOM4101', judul: 'Pengantar Ilmu Komunikasi', harga: 48000, stok: 20, gambar: '/Asset/Pengantar.png' },
        { id: 9, kode: 'EKMA4116', judul: 'Manajemen Pemasaran', harga: 70000, stok: 0, gambar: '/Asset/manajemen.jpg' }, // Stok 0 untuk tes "Habis"
        { id: 10, kode: 'SATS4121', judul: 'Metode Statistik 1', harga: 58000, stok: 7, gambar: '/Asset/Metode 1.jpg' },
        { id: 11, kode: 'ISIP4110', judul: 'Pengantar Sosiologi', harga: 45000, stok: 4, gambar: '/Asset/Sosiologi.jpg' },
        { id: 12, kode: 'MKDK4001', judul: 'Pengantar Pendidikan', harga: 52000, stok: 12, gambar: '/Asset/Pendidikan.jpg' },
        { id: 13, kode: 'LUHT4219', judul: 'Pengantar Ilmu Pertanian', harga: 65000, stok: 6, gambar: '/Asset/Pertanian.jpg' },
        { id: 14, kode: 'MSIM4201', judul: 'Sistem Operasi', harga: 80000, stok: 2, gambar: '/Asset/Sistem.jpg' }, // Stok menipis
        { id: 15, kode: 'IPEM4320', judul: 'Sistem Pemerintahan Indo', harga: 54000, stok: 9, gambar: '/Asset/indo.jpg' },
      ],
    };
  },
  computed: {
    filteredBooks() {
      if (!this.searchQuery) return this.books;
      return this.books.filter(book =>
        book.judul.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
        book.kode.toLowerCase().includes(this.searchQuery.toLowerCase())
      );
    },
  },
  methods: {
    handleSearch(query) {
      this.searchQuery = query;
    },
    addToCart(bookId) {
      const book = this.books.find(b => b.id === bookId);
      if (book && book.stok > 0) {
        const existingItem = this.cart.find(item => item.id === bookId);
        if (existingItem) {
          existingItem.jumlah += 1;
        } else {
          this.cart.push({
            id: book.id,
            title: book.judul,
            price: book.harga,
            jumlah: 1
          });
        }
        book.stok--;
      }
    },
    removeFromCart(index) {
     
      const itemToRemove = this.cart[index];
      
      
      const book = this.books.find(b => b.id === itemToRemove.id);
      
      
      if (book) {
        book.stok += itemToRemove.jumlah; // Kembalikan berdasarkan jumlah
      }

     
      this.cart.splice(index, 1);
    },
    handleCheckout({ customerName, totalPrice }) {
      const confirmCheckout = confirm(`Apakah ${customerName} yakin ingin checkout dengan total ${this.formatRupiah(totalPrice)}?`);
      if (confirmCheckout) {
        this.cart = [];

       
        alert(`Terima kasih ${customerName}, total belanja Anda adalah ${this.formatRupiah(totalPrice)}`);
      }
    },
    formatRupiah(value) {
      return 'Rp ' + value.toLocaleString('id-ID');
    }
  },
  watch: {
    searchQuery(newVal) {
      console.log('Search query changed to:', newVal);
    },
    
  },
};
</script>

<style>

body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #8CE4FF;
}

#app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}


.main-content {
  display: grid;
  grid-template-columns: 3fr 1fr; 
  gap: 30px;
  margin-top: 20px;
  align-items: start; 
}

/* Styling untuk footer */
footer {
  text-align: center;
  margin-top: 40px;
  padding: 20px;
  background-color: #305669;
  border-top: 1px solid #ccc;
  font-size: 14px;
  color: white;
}

@media (max-width: 768px) {
  .main-content {
    grid-template-columns: 1fr;
  }
}
</style>