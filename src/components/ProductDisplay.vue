<template>
<div class="page" :class="pageClass">
    <div class="card" v-if="!loading">
        <!-- IMAGE -->
        <img v-if="isAvailable" :src="product.image" class="product-image" alt="product" />

        <!-- CONTENT -->
        <div v-if="isAvailable" class="content">
            <h2 class="title">{{ product.title }}</h2>
            <p class="category">{{ product.category }}</p>

            <div class="rating">
              <span class="rate-text">{{ product.rating.rate }}/5</span>

              <div class="dots">
                <span v-for="i in 5" :key="i" class="dot" :class="{ active: i <= Math.round(product.rating.rate) }"></span>
              </div>
            </div>

            <p class="description">{{ product.description }}</p>

            <h3 class="price">${{ product.price }}</h3>

            <div class="actions">
                <button class="btn primary">Buy now</button>
                <button class="btn secondary" @click="nextProduct">
                    Next product
                </button>
            </div>
        </div>

        <!-- UNAVAILABLE -->
        <div v-else class="unavailable">
            <p>This product is unavailable to show</p>
            <button class="btn secondary" @click="nextProduct">
                Next product
            </button>
        </div>
    </div>

    <!-- LOADER -->
    <div v-if="loading" class="loader">Loading...</div>
</div>
</template>

<script>
export default {
    name: "ProductDisplay",
    data() {
        return {
            index: 1,
            product: {},
            loading: false,
        };
    },

    computed: {
        isMen() {
            return this.product.category === "men's clothing";
        },
        isWomen() {
            return this.product.category === "women's clothing";
        },
        isAvailable() {
            return this.isMen || this.isWomen;
        },
        pageClass() {
            if (this.isMen) return "page-men";
            if (this.isWomen) return "page-women";
            return "page-unavailable";
        },
    },

    methods: {
        async fetchProduct() {
            this.loading = true;

            try {
                const res = await fetch(
                    `https://fakestoreapi.com/products/${this.index}`
                );
                const data = await res.json();

                if (
                    data.category === "men's clothing" ||
                    data.category === "women's clothing"
                ) {
                    this.product = data;
                } else {
                    this.product = data; // tetap disimpan → tampil unavailable
                }
            } catch (error) {
                console.error(error);
            } finally {
                this.loading = false;
            }
        },

        nextProduct() {
            this.index++;
            if (this.index > 20) this.index = 1;
            this.fetchProduct();
        },
    },

    mounted() {
        this.fetchProduct();
    },
};
</script>
