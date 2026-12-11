
<script setup>
import { useCarrinhoStore } from '@/stores/carrinhoStore'
import { ref } from 'vue'
import CardPadrao from '@/components/CardPadrao.vue'

const carrinho = useCarrinhoStore()

/* Bolos */
import cardapio_bolo from '@/images/cardapio/cardapio_bolo.jpg'
import cardapio_bolo2 from '@/images/cardapio/cardapio_bolo2.jpg'
import cardapio_bolo3 from '@/images/cardapio/cardapio_bolo3.jpg'
import cardapio_bolo4 from '@/images/cardapio/cardapio_bolo4.jpg'
import cardapio_bolo5 from '@/images/cardapio/cardapio_bolo5.jpg'

/* Cafés */
import cardapio_cafe from '@/images/cardapio/cardapio_cafe.jpg'
import cardapio_cafe2 from '@/images/cardapio/cardapio_cafe2.jpg'
import cardapio_cafe3 from '@/images/cardapio/cardapio_cafe3.jpg'
import cardapio_cafe4 from '@/images/cardapio/cardapio_cafe4.jpg'
import cardapio_cafe5 from '@/images/cardapio/cardapio_cafe5.jpg'

/* Waffles */
import cardapio_weffle from '@/images/cardapio/cardapio_weffle.jpg'
import cardapio_weffle2 from '@/images/cardapio/cardapio_weffle2.jpg'
import cardapio_weffle3 from '@/images/cardapio/cardapio_weffle3.jpg'
import cardapio_weffle4 from '@/images/cardapio/cardapio_weffle4.jpg'
import cardapio_weffle5 from '@/images/cardapio/cardapio_weffle5.jpg'

/* Biscoitos */
import cardapio_biscoito from '@/images/cardapio/cardapio_biscoito.jpg'
import cardapio_biscoito2 from '@/images/cardapio/cardapio_biscoito2.jpg'
import cardapio_biscoito3 from '@/images/cardapio/cardapio_biscoito3.jpg'
import cardapio_biscoito4 from '@/images/cardapio/cardapio_biscoito4.jpg'
import cardapio_biscoito5 from '@/images/cardapio/cardapio_biscoito5.jpg'

/* Croissants */
import cardapio_croissant from '@/images/cardapio/cardapio_croissant.jpg'
import cardapio_croissant2 from '@/images/cardapio/cardapio_croissant2.jpg'
import cardapio_croissant3 from '@/images/cardapio/cardapio_croissant3.jpg'
import cardapio_croissant4 from '@/images/cardapio/cardapio_croissant4.jpg'
import cardapio_croissant5 from '@/images/cardapio/cardapio_croissant5.jpg'

/* Salgados */
import cardapio_salgado from '@/images/cardapio/cardapio_salgado.jpg'
import cardapio_salgado2 from '@/images/cardapio/cardapio_salgado2.jpg'
import cardapio_salgado3 from '@/images/cardapio/cardapio_salgado3.jpg'
import cardapio_salgado4 from '@/images/cardapio/cardapio_salgado4.jpg'
import cardapio_salgado5 from '@/images/cardapio/cardapio_salgado5.jpg'


const bolos = ref([
    {
        id: 1,
        name: 'Mini Bolo de Chocolate com Morangos',
        description: 'Massa de chocolate macia, coberta com chocolate e morangos frescos.',
        image: cardapio_bolo,
        price: 12
    },
    {
        id: 2,
        name: 'Bolo de Chocolate Trufado',
        description: 'Bolo de chocolate com recheio cremoso de trufa e sabor intenso de cacau.',
        image: cardapio_bolo2,
        price: 10
    },
    {
        id: 3,
        name: 'Cheesecake de Frutas Vermelhas',
        description: 'Sobremesa cremosa de queijo sobre uma base crocante, com cobertura de frutas vermelhas.',
        image: cardapio_bolo3,
        price: 15
    },
    {
        id: 4,
        name: 'Red Velvet',
        description: 'Bolo de massa vermelha aveludada, acompanhado de um delicioso creme de queijo.',
        image: cardapio_bolo4,
        price: 15
    },
    {
        id: 5,
        name: 'Cenoura com Chocolate',
        description: 'Bolo fofinho de cenoura com uma deliciosa cobertura de chocolate.',
        image: cardapio_bolo5,
        price: 15
    }
])

const cafes = ref([
    {
        id: 1,
        name: 'Cappuccino com Chantilly',
        description: 'Café espresso combinado com leite vaporizado, chocolate e uma camada de chantilly.',
        image: cardapio_cafe,
        price: 12
    },
    {
        id: 2,
        name: 'Latte Gelado Cremoso',
        description: 'Café espresso com leite gelado e cremoso, servido com bastante gelo.',
        image: cardapio_cafe2,
        price: 10
    },
    {
        id: 3,
        name: 'Mocha com Chantilly',
        description: 'Combinação de café espresso, leite e chocolate, finalizada com chantilly.',
        image: cardapio_cafe3,
        price: 15
    },
    {
        id: 4,
        name: 'Affogato',
        description: 'Sobremesa italiana que combina uma bola de sorvete com uma dose de café espresso.',
        image: cardapio_cafe4,
        price: 15
    },
    {
        id: 5,
        name: 'Batido de Chocolate com Chantilly',
        description: 'Bebida gelada e cremosa de chocolate, finalizada com uma generosa camada de chantilly.',
        image: cardapio_cafe5,
        price: 15
    }
])

const waffles = ref([
    {
        id: 1,
        name: 'Waffle de Banana e Chocolate',
        description: 'Waffle crocante por fora e macio por dentro, acompanhado de banana e chocolate.',
        image: cardapio_weffle,
        price: 12
    },
    {
        id: 2,
        name: 'Waffle com Sorvete',
        description: 'Waffle quentinho servido com uma bola de sorvete para uma combinação deliciosa.',
        image: cardapio_weffle2,
        price: 10
    },
    {
        id: 3,
        name: 'Waffle Sanduíche Recheado',
        description: 'Waffle preparado em formato de sanduíche, com recheio cremoso entre suas camadas.',
        image: cardapio_weffle3,
        price: 15
    },
    {
        id: 4,
        name: 'Waffle Recheado',
        description: 'Waffle dourado com um delicioso recheio que deixa cada pedaço ainda mais especial.',
        image: cardapio_weffle4,
        price: 15
    },
    {
        id: 5,
        name: 'Waffle com Acompanhamentos',
        description: 'Waffle servido com acompanhamentos variados para deixar a experiência ainda mais saborosa.',
        image: cardapio_weffle5,
        price: 15
    }
])

const biscoitos = ref([
    {
        id: 1,
        name: 'Cookies',
        description: 'Biscoitos crocantes por fora e macios por dentro, com deliciosas gotas de chocolate.',
        image: cardapio_biscoito,
        price: 12
    },
    {
        id: 2,
        name: 'Bolachinha de Goiabada',
        description: 'Biscoitinhos delicados e amanteigados, com um pedaço de goiabada no centro.',
        image: cardapio_biscoito2,
        price: 10
    },
    {
        id: 3,
        name: 'Danish Cookies',
        description: 'Biscoitos amanteigados de origem dinamarquesa, com textura delicada e sabor de manteiga.',
        image: cardapio_biscoito3,
        price: 15
    },
    {
        id: 4,
        name: 'Biscoitos Natalinos',
        description: 'Biscoitos especiais com formatos decorativos e sabor delicado, perfeitos para acompanhar um café.',
        image: cardapio_biscoito4,
        price: 15
    },
    {
        id: 5,
        name: 'Biscoitos de Aveia',
        description: 'Biscoitos preparados com aveia, com textura levemente crocante e sabor caseiro.',
        image: cardapio_biscoito5,
        price: 15
    }
])

const croissant = ref([
    {
        id: 1,
        name: 'Croissant Tradicional',
        description: 'Clássico francês de massa folhada, com camadas leves, crocantes e amanteigadas.',
        image: cardapio_croissant,
        price: 12
    },
    {
        id: 2,
        name: 'Croissant Recheado',
        description: 'Croissant de massa folhada e dourada, com um delicioso recheio cremoso.',
        image: cardapio_croissant2,
        price: 10
    },
    {
        id: 3,
        name: 'Croissant com Cobertura',
        description: 'Croissant amanteigado e crocante, finalizado com uma cobertura doce e saborosa.',
        image: cardapio_croissant3,
        price: 15
    },
    {
        id: 4,
        name: 'Croissant com Sorvete',
        description: 'Croissant quentinho e folhado servido com sorvete, unindo texturas e temperaturas.',
        image: cardapio_croissant4,
        price: 15
    },
    {
        id: 5,
        name: 'Croissant Recheado com Chocolate',
        description: 'Massa folhada e amanteigada, recheada com chocolate cremoso.',
        image: cardapio_croissant5,
        price: 15
    }
])

const salgados = ref([
    {
        id: 1,
        name: 'Pão de Queijo Tradicional',
        description: 'Clássico pão de queijo brasileiro, com casquinha dourada e interior macio e cheio de queijo.',
        image: cardapio_salgado,
        price: 12
    },
    {
        id: 2,
        name: 'Empada de Frango',
        description: 'Massa delicada e amanteigada, recheada com frango temperado e desfiado.',
        image: cardapio_salgado2,
        price: 10
    },
    {
        id: 3,
        name: 'Bolinha de Queijo',
        description: 'Salgadinho de massa macia com recheio de queijo derretido e casquinha crocante.',
        image: cardapio_salgado3,
        price: 15
    },
    {
        id: 4,
        name: 'Coxinha de Frango Cremosa',
        description: 'Massa macia em formato de coxinha, recheada com frango desfiado e cremoso.',
        image: cardapio_salgado4,
        price: 15
    },
    {
        id: 5,
        name: 'Biscoito de Polvilho',
        description: 'Biscoito leve e crocante, feito à base de polvilho, perfeito para acompanhar um café.',
        image: cardapio_salgado5,
        price: 15
    }
])

</script>

<template>
    <main>
        <h2>Cardápio</h2>
        <p>Explore nosso cardápio, conheça nossas delícias e escolha seus favoritos para aproveitar!</p>

        <h3>Bolos e Tortas</h3>
        <section>
            <CardPadrao
                v-for="item in bolos"
                :key="item.id"
                :id="item.id"
                :imagem="item.image"
                :titulo="item.name"
                :descricao="item.description"
                :preco="item.price"
                @adicionar="carrinho.adicionar"
            />
        </section>

        <h3>Cafés</h3>
        <section>
            <CardPadrao
                v-for="item in cafes"
                :key="item.id"
                :id="item.id"
                :imagem="item.image"
                :titulo="item.name"
                :descricao="item.description"
                :preco="item.price"
                @adicionar="carrinho.adicionar"
            />
        </section>

        <h3>Waffles</h3>
        <section>
            <CardPadrao
                v-for="item in waffles"
                :key="item.id"
                :id="item.id"
                :imagem="item.image"
                :titulo="item.name"
                :descricao="item.description"
                :preco="item.price"
                @adicionar="carrinho.adicionar"
            />
        </section>

        <h3>Biscoitos</h3>
        <section>
            <CardPadrao
                v-for="item in biscoitos"
                :key="item.id"
                :id="item.id"
                :imagem="item.image"
                :titulo="item.name"
                :descricao="item.description"
                :preco="item.price"
                @adicionar="carrinho.adicionar"
            />
        </section>

        <h3>Croissant</h3>
        <section>
            <CardPadrao
                v-for="item in croissant"
                :key="item.id"
                :id="item.id"
                :imagem="item.image"
                :titulo="item.name"
                :descricao="item.description"
                :preco="item.price"
                @adicionar="carrinho.adicionar"
            />
        </section>

        <h3>Salgados</h3>
        <section>
            <CardPadrao
                v-for="item in salgados"
                :key="item.id"
                :id="item.id"
                :imagem="item.image"
                :titulo="item.name"
                :descricao="item.description"
                :preco="item.price"
                @adicionar="carrinho.adicionar"
            />
        </section>
    </main>
</template>

<style scoped>
main {
    width: 100%;
    max-width: 1500px;
    margin: 0 auto;
    padding: 1.2rem 2rem 3rem;
}

h2 {
    font-size: 2rem;
    font-weight: 500;
    padding-top: 0.5rem;
    margin-bottom: 0.3rem;
    color: #472820;
}

main > p {
    font-size: 0.95rem;
    font-weight: 400;
    line-height: 1.4;
    padding-bottom: 1rem;
    max-width: 550px;
    color: #55504A;
}

h3 {
    font-size: 1.25rem;
    font-weight: 500;
    color: #472820;
    margin: 0.8rem 0 0.6rem;
}

section {
    display: flex;
    flex-wrap: nowrap;
    justify-content: space-between;
    align-items: stretch;
    gap: 1rem;
    width: 100%;
}

section :deep(.card) {
    width: 100%;
    max-width: 300px;
    min-width: 0;
    flex: 1 1 0;
}

@media (max-width: 768px) {
    main {
        padding: 1rem 1.2rem 2rem;
    }

    section {
        gap: 0.8rem;
        overflow-x: auto;
    }

    section :deep(.card) {
        flex: 0 0 240px;
    }

    h2 {
        font-size: 1.8rem;
    }

    h3 {
        font-size: 1.15rem;
    }
}

@media (max-width: 480px) {
    main {
        padding: 1rem;
    }

    section :deep(.card) {
        flex-basis: 220px;
    }

    h2 {
        font-size: 1.6rem;
    }

    h3 {
        font-size: 1.1rem;
    }
}
</style>
