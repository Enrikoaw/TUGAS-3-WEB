<template>
  <div class="cart-container">
    <h3>Keranjang Belanja</h3>

    <div v-if="cart.length === 0" class="empty-msg">
      Keranjang masih kosong.
    </div>

    <div v-else>
      <ul class="cart-list">
        <li v-for="(item, index) in cart" :key="index" class="cart-item">
          <div class="item-details">
            <span class="item-title">{{ item.title }}</span>
            <span class="item-price">
              {{ item.jumlah ? item.jumlah + 'x' : '' }} 
              {{ formatRupiah(item.price) }}
            </span>
          </div>
          
          <button @click="$emit('remove-item', index)" class="btn-del" title="Hapus Item">
            X
          </button>
        </li>
      </ul>

      <hr />

      <div class="total">
        <strong>Total: {{ formatRupiah(totalPrice) }}</strong>
      </div>

      <div class="checkout-section">
        <label>Nama Pemesan:</label>
        <input 
          type="text" 
          v-model="customerName" 
          placeholder="Masukkan nama Anda..."
          class="input-name"
        >
        <button @click="triggerCheckout" class="btn-checkout">Checkout</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AppCart',
  props: {
    cart: {
      type: Array,
      required: true,
      default: () => []
    }
  },
  data() {
    return {
      customerName: ''
    };
  },
  computed: {
    // Menghitung total harga (mempertimbangkan jumlah barang jika ada logic jumlah)
    totalPrice() {
      return this.cart.reduce((sum, item) => {
        const qty = item.jumlah || 1; // Default ke 1 jika data jumlah belum ada
        return sum + (item.price * qty);
      }, 0);
    }
  },
  watch: {
    // WATCHER: Memantau jika item lebih dari 5
    cart: {
      handler(newVal) {
        // Hitung total item fisik
        const totalItems = newVal.reduce((sum, item) => sum + (item.jumlah || 1), 0);
        if (totalItems > 5) {
          alert('Perhatian: Keranjang Anda sudah lebih dari 5 item!');
        }
      },
      deep: true
    }
  },
  methods: {
    formatRupiah(value) {
      return 'Rp ' + value.toLocaleString('id-ID');
    },
    triggerCheckout() {
      
      if (!this.customerName.trim()) {
        alert('Mohon isi nama pemesan terlebih dahulu!');
        return;
      }

      
      this.$emit('checkout', {
        customerName: this.customerName,
        totalPrice: this.totalPrice
      });

      
      this.customerName = '';
    }
  }
};
</script>

<style scoped>
.cart-container {
  background-color: #ffffff;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
  border: 1px solid #eaeaea;
  
  
  position: sticky;
  top: 20px;
  height: fit-content;
}

.cart-container h3 {
  margin-top: 0;
  color: #2c3e50;
  border-bottom: 2px solid #3498db;
  padding-bottom: 10px;
}

.empty-msg {
  color: #95a5a6;
  font-style: italic;
  text-align: center;
  padding: 20px 0;
}

.cart-list {
  list-style: none;
  padding: 0;
  max-height: 300px;
  overflow-y: auto; 
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  border-bottom: 1px dashed #e0e0e0;
}

.item-details {
  display: flex;
  flex-direction: column;
}

.item-title {
  font-weight: bold;
  font-size: 0.9em;
}

.item-price {
  font-size: 0.8em;
  color: #666;
}

.btn-del {
  background-color: #e74c3c;
  border: none;
  color: white;
  width: 24px;
  height: 24px;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.8em;
}

.btn-del:hover {
  background-color: #c0392b;
}

.total {
  margin-top: 15px;
  font-size: 1.1em;
  text-align: right;
}

.checkout-section {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  background-color: #f9f9f9;
  padding: 15px;
  border-radius: 8px;
}

.input-name {
  padding: 10px;
  margin-top: 5px;
  border: 1px solid #ccc;
  border-radius: 6px;
  outline: none;
}

.btn-checkout {
  margin-top: 10px;
  background-color: #27ae60;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
}

.btn-checkout:hover {
  background-color: #219150;
}
</style>