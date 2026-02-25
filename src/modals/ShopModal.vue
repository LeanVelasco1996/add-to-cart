<script>
export default {
    props: {
        product: Object
    },
    methods: {
        close() {
            this.$emit('close')
        },
        addItem() {
            this.$emit('add', this.product)
        }
    }
}
</script>

<template>
    <div @click="close" class="fixed inset-0 bg-black/50 flex justify-center items-center">

        <div @click.stop class="bg-white border border-amber-300 p-8 rounded-xl w-96 text-center shadow-xl">

            <img :src="product.img" class="w-72 h-72 object-cover mx-auto rounded-lg" />

            <h2 class="text-2xl font-bold mt-4 text-amber-600">
                {{ product.name }}
            </h2>

            <p class="mt-2 text-gray-600">
                {{ product.description }}
            </p>

            <p class="text-xl mt-2 font-semibold">
                ₱ {{ product.price }}
            </p>

            <button @click="addItem"
                class="mt-4 bg-amber-500 text-white px-4 py-2 rounded-lg hover:bg-amber-600 transition">
                Add to Cart
            </button>

        </div>
    </div>
</template>