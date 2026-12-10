<script setup>

defineProps({
    id: {
        type: Number,
        required: true
    },
    imagem: {
        type: String
    },
    titulo: {
        type: String,
        required: true
    },
    preco: {
        type: Number,
        required: true
    }
})

const emit = defineEmits(['adicionar'])

</script>

<template>
    <div class="card">

        <img v-if="imagem" :src="imagem" alt="">

        <div class="card-info">

            <h3>{{ titulo }}</h3>

            <button
                @click="emit('adicionar', { id, nome: titulo, imagem, preco })"
                aria-label="Adicionar ao carrinho"
            >
                +
            </button>

        </div>

    </div>
</template>

<style scoped>
div.card {
    width: 300px;
    border-radius: 2rem;
    background-color: #ffffff;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    margin: 1rem;
    padding-bottom: 1rem;
}

div img {
    width: 100%;
    height: 180px;
}

div.card div {
    padding: 12px 16px;
    color: #333333;
}

div.card h3 {
    margin: 4px 4px 4px 0.8rem;
    font-size: 1.1rem;
}

div.card p {
    margin: 8px;
    font-size: 0.9rem;
    color: #444444;
}

button {
    margin: 0.8rem;
    padding: 0.7rem 1rem;
    border: none;
    border-radius: 1rem;
    background-color: #472820;
    color: #F6F4E9;
    cursor: pointer;
}
.card-info {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1rem 1.5rem;
}

.card-info h3 {
    margin: 0;
    font-size: 1.1rem;
    color: #472820;
}

.card-info button {
    width: 40px;
    height: 40px;
    border: 2px solid #000000;
    border-radius: 50%;
    background-color: transparent;
    color: #000000;
    font-size: 28px;
    font-weight: 300;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    padding: 0;
    margin: 0;
    line-height: 1;
}
</style>
