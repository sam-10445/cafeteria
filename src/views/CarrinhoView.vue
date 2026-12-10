<script setup>

import { useCarrinhoStore } from '@/stores/carrinhoStore'

const carrinho = useCarrinhoStore()

</script>

<template>

    <main>

        <section id="principal">
            <h2>Carrinho</h2>
            <p>Visualize suas informações, seus itens e finalize sua compra!</p>
        </section>

        <section id="produtos">

            <div v-if="carrinho.itens.length > 0">

                <div
                    class="produto"
                    v-for="item in carrinho.itens"
                    :key="item.id"
                >

                    <img :src="item.imagem" :alt="item.nome">

                    <div class="informacoes">

                        <h3>{{ item.nome }}</h3>

                        <p>Quantidade: {{ item.quantidade }}</p>

                        <p>
                            R$ {{ (item.preco * item.quantidade).toFixed(2) }}
                        </p>

                        <button @click="carrinho.remover(item.id)">
                            Remover
                        </button>

                    </div>

                </div>

                <div class="total">
                    <h3>
                        TOTAL: R$ {{ carrinho.total.toFixed(2) }}
                    </h3>
                </div>

            </div>

            <p v-else>Seu carrinho está vazio.</p>

        </section>

    </main>

</template>

<style scoped>

main {
    width: 80%;
    margin: 1rem auto;
}

#principal {
    font-size: 2rem;
}

#principal p {
    width: 50%;
}

.produto {
    display: flex;
    align-items: center;
    gap: 1.5rem;
    margin: 2rem 0;
    padding: 1rem;
    background-color: #ffffff;
    border-radius: 1rem;
}

.produto img {
    width: 150px;
    height: 120px;
    object-fit: cover;
    border-radius: 1rem;
}

.informacoes {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
}

button {
    width: fit-content;
    padding: 0.6rem 1rem;
    border: none;
    border-radius: 1rem;
    background-color: #472820;
    color: #F6F4E9;
    cursor: pointer;
}

.total {
    text-align: right;
    margin: 2rem 0;
}

</style>
