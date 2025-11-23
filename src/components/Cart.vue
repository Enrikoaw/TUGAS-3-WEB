<template>
  <div class="cart-container">
    <h3>Keranjang Belanja</h3>

    <div v-if="cart.length === 0" class="empty-msg">
      Keranjang Anda kosong.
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
          <button @click="$emit('remove-item', index)" class="btn-del">X</button>
        </li>
      </ul>

      <div class="total">
        <strong>Total: {{ formatRupiah(totalPrice) }}</strong>
      </div>

      <div class="checkout-section">
        <label>Nama Pemesan:</label>
        <input 
          type="text" 
          v-model="customerName" 
          placeholder="Masukkan nama..."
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
    totalPrice() {
      return this.cart.reduce((sum, item) => sum + (item.price * (item.jumlah || 1)), 0);
    }
  },
  watch: {
    cart: {
      handler(newVal) {
        const totalItems = newVal.reduce((sum, item) => sum + (item.jumlah || 1), 0);
        if (totalItems > 5) {
          alert('Maksimal 5 buku dalam satu pesanan!');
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
      // 1. Cek apakah nama diisi
      if (!this.customerName.trim()) {
        alert('Mohon isi nama pemesan!');
        return;
      }

      // 2. KIRIM SINYAL 'checkout' ke App.vue
      // (Disini kita TIDAK melakukan alert sukses, biarkan App.vue yang melakukannya)
      this.$emit('checkout', {
        customerName: this.customerName,
        totalPrice: this.totalPrice
      });

      // 3. Reset input nama
      this.customerName = '';
    }
  }
};
</script>

<style scoped>

.cart-container {
  background-color: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  border: 1px solid #ddd;
  position: sticky;
  top: 20px;
}
.cart-list { padding: 0; list-style: none; max-height: 300px; overflow-y: auto; }
.cart-item { display: flex; justify-content: space-between; border-bottom: 1px dashed #ccc; padding: 10px 0; }
.btn-del { background: #e74c3c; color: #fff; border: none; border-radius: 4px; padding: 5px 10px; cursor: pointer; }
.total { margin-top: 15px; text-align: right; font-size: 1.1em; border-top: 2px solid #333; padding-top: 10px; }
.checkout-section { background: #f9f9f9; padding: 15px; margin-top: 15px; border-radius: 8px; }
.input-name { width: 90%; padding: 8px; margin-bottom: 10px; border: 1px solid #ccc; border-radius: 4px; }
.btn-checkout { width: 100%; background: #2ecc71; color: white; border: none; padding: 10px; border-radius: 4px; font-weight: bold; cursor: pointer; }
.btn-checkout:hover { background: #27ae60; }
</style>