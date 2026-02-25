<script>
import ShopModal from '../modals/ShopModal.vue'
import CartModal from '../modals/CartModal.vue'

export default {
    components: {
        ShopModal,
        CartModal
    },

    data() {
        return {
            currentView: 'home',
            selectedProduct: null,
            cart: [],

            // ✅ PRODUCTS ARRAY
            products: [
                {
                    id: 1,
                    name: 'Maria Clara Dress',
                    img: 'https://th.bing.com/th/id/OIP.LK4J4qBpmR4jJeGcwbcr3QAAAA?w=140&h=159&c=7&r=0&o=7&cb=defcache2&pid=1.7&rm=3&defcache=1',
                    price: 1999,
                    description: 'Elegant traditional Filipiniana dress perfect for formal occasions.'
                },
                {
                    id: 2,
                    name: 'Spanish Terno',
                    img: 'https://i.pinimg.com/originals/e6/49/cc/e649cc56e431c652d5b32458d60204e9.jpg',
                    price: 2499,
                    description: 'Classic Spanish-inspired gown with timeless beauty.'
                },
                {
                    id: 4,
                    name: 'Modern Filipina',
                    img: 'https://i.pinimg.com/736x/de/44/39/de4439338455ccd861f884bd3872d4f1.jpg',
                    price: 2999,
                    description: 'Modern Filipiniana fusion designed for confident women.'
                },
                {
                    id: 5,
                    name: 'Nadine Lustre fre:Mang tomas',
                    img: 'https://philnews.ph/wp-content/uploads/2021/08/Nadine-Lustre-4.jpg',
                    price: 2999,
                    description: 'Modern Filipiniana fusion designed for confident women.'
                },
                {
                    id: 6,
                    name: 'MJ Lastimosa free:National Cost',
                    img: 'https://th.bing.com/th/id/OIP._Y8o7HjFClFDu21hw7zV5gHaLI?w=202&h=304&c=7&r=0&o=7&pid=1.7&rm=3',
                    price: 2999,
                    description: 'Modern Filipiniana fusion designed for confident women.'
                },
                {
                    id: 7,
                    name: 'Eznyr Ronallo',
                    img: 'https://static.independent.co.uk/s3fs-public/thumbnails/image/2012/12/06/19/Andy-Serkis-1-ap.jpg?width=1200',
                    price: 2999,
                    description: 'Modern Filipiniana fusion designed for confident women.'
                }
            ]
        }
    },

    computed: {
        cartCount() {
            return this.cart.length
        }
    },

    methods: {
        goHome() {
            this.currentView = 'home'
        },
        openShop() {
            this.currentView = 'shop'
        },
        openCart() {
            this.currentView = 'cart'
        },
        openProduct(product) {
            this.selectedProduct = product
        },
        closeProductModal() {
            this.selectedProduct = null
        },
        addToCart(product) {
            this.cart.push(product)
            this.selectedProduct = null
        },
        closeCart() {
            this.currentView = 'home'
        }
    }
}
</script>

<template>
    <div class="min-h-screen bg-white text-black">

        <!-- NAVBAR -->
        <nav class="flex justify-between items-center px-10 py-6 bg-white border-b border-amber-500 shadow-sm">

            <h1 class="text-3xl font-bold tracking-widest text-amber-600">
                MARIA CLARA
            </h1>

            <div class="flex gap-10 text-lg font-semibold">

                <button @click="goHome" class="hover:text-amber-600 transition">
                    Home
                </button>

                <button @click="openShop" class="hover:text-amber-600 transition">
                    Shop
                </button>

                <button @click="openCart" class="relative hover:text-amber-600 transition">
                    Cart

                    <span v-if="cartCount > 0"
                        class="absolute -top-3 -right-4 bg-amber-500 text-white text-xs px-2 py-1 rounded-full">
                        {{ cartCount }}
                    </span>
                </button>

            </div>
        </nav>

        <!-- 🧵 HOME WITH PH FASHION COLLAGE -->
        <div v-if="currentView === 'home'" class="relative h-[85vh] flex items-center justify-center overflow-hidden">
            <!-- collage background -->
            <div class="absolute inset-0 grid grid-cols-2 md:grid-cols-4 gap-2 opacity-30">

                <img class="w-full h-full object-cover"
                    src="https://tse4.mm.bing.net/th/id/OIP.xH6tChXJyT0eEQmjMtDzKwHaJQ?rs=1&pid=ImgDetMain&o=7&rm=3" />

                <img class="w-full h-full object-cover"
                    src="https://cdn.tatlerasia.com/tatlerasia/i/2022/09/12103519-screenshot-2022-09-12-103410_cover_1082x733.jpg" />

                <img class="w-full h-full object-cover"
                    src="https://tse2.mm.bing.net/th/id/OIP.IiQvXBvBIxTbX2gT_JotUAHaHa?rs=1&pid=ImgDetMain&o=7&rm=3" />

                <img class="w-full h-full object-cover"
                    src="https://tse4.mm.bing.net/th/id/OIP.QT2L6gRo9LhloD98swzX2AHaJO?rs=1&pid=ImgDetMain&o=7&rm=3" />

            </div>

            <!-- dark overlay (10% black) -->
            <div class="absolute inset-0 bg-black/40"></div>

            <!-- content -->
            <div class="relative text-center px-6">

                <h2 class="text-5xl md:text-6xl font-serif text-white mb-6">
                    Filipino Fashion Icons
                </h2>

                <p class="text-amber-300 text-lg md:text-xl font-semibold">
                    Featuring Marina Summers • Minty Fresh • Khianna With a K • Arizona Brandy
                </p>

                <button @click="openShop"
                    class="mt-8 bg-amber-500 text-white px-8 py-3 rounded-xl text-lg font-semibold hover:bg-amber-600 transition shadow-lg">
                    Shop Filipiniana
                </button>

            </div>
        </div>

        <!-- SHOP PAGE -->
        <div v-if="currentView === 'shop'" class="p-10 grid grid-cols-1 md:grid-cols-3 gap-8">

            <div v-for="product in products" :key="product.id"
                class="bg-white border border-amber-200 p-6 rounded-xl shadow-md text-center hover:shadow-xl transition">

                <img :src="product.img" class="w-full h-60 object-cover rounded-lg" />

                <h3 class="text-xl font-bold mt-4 text-amber-600">
                    {{ product.name }}
                </h3>

                <p class="mt-2 text-gray-600">
                    {{ product.description }}
                </p>

                <p class="mt-2 text-lg font-semibold text-black">
                    ₱ {{ product.price }}
                </p>

                <button @click="openProduct(product)"
                    class="mt-4 bg-amber-500 text-white px-4 py-2 rounded-lg hover:bg-amber-600 transition">
                    View Product
                </button>

            </div>
        </div>

        <ShopModal v-if="selectedProduct" :product="selectedProduct" @close="closeProductModal" @add="addToCart" />

        <CartModal v-if="currentView === 'cart'" :cartItems="cart" @close="closeCart" />

    </div>
</template>