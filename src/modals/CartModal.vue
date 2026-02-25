<script>
export default {
    props: {
        cartItems: Array
    },
    methods: {
        close() {
            this.$emit('close')
        }
    }
}
</script>

<template>
    <div class="fixed inset-0 bg-black/50 flex justify-center items-center">

        <div class="bg-white border border-amber-300 p-8 rounded-xl w-[600px] max-h-[80vh] overflow-y-auto shadow-xl">

            <h2 class="text-2xl font-bold text-center text-amber-600 mb-6">
                Your Cart
            </h2>

            <div v-if="cartItems.length === 0" class="text-center text-gray-500">
                Your cart is empty.
            </div>

            <div v-for="item in cartItems" :key="item.id" class="flex gap-4 border-b border-amber-100 py-4">

                <img :src="item.img" class="w-24 h-24 object-cover rounded-lg" />

                <div>
                    <h3 class="font-bold text-lg">
                        {{ item.name }}
                    </h3>

                    <p class="text-gray-600">
                        {{ item.description }}
                    </p>

                    <p class="mt-1 font-semibold text-black">
                        ₱ {{ item.price }}
                    </p>
                </div>

            </div>

            <div class="text-center mt-6">
                <button @click="close"
                    class="bg-amber-500 text-white px-4 py-2 rounded-lg hover:bg-amber-600 transition">
                    Close
                </button>
            </div>

        </div>
    </div>
</template>