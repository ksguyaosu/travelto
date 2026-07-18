<script >
    
export default {
    props: ['item'],
    methods: {
        buyTour () {
            console.log(this.item);
            
        }
    }
}

</script>


<template>
    <div class="cardContainer">
        <div class="cardWrapper" v-for="item in item">
            <img src="" alt="">
            <h1> {{ item.title }} </h1>
            <p> {{ item.desc }} </p>
            <button class="buyTour" @click="buyTour">Оформить тур</button>
        </div>
    </div>
    
</template>

<style scoped>
    .cardContainer {
        display: grid;
        grid-template-columns: auto auto;
        gap: 35px;
        margin-top: 4vh;
        
    }
    .cardWrapper {
        width: 30vw;
        height: 25vh;
        border: 3px solid #FF6800;
        display: inline;
        text-align: start;
        padding-left: 30px;
        border-radius: 20px;
    }
    .cardWrapper:hover {
        box-shadow: 2px 2px 2px 2px rgb(0 0 0 / 20%);
    }
    .buyTour {
        padding: 0.8vw;
        border-radius: 7px;
        outline: none;
        text-decoration: none;
        cursor: pointer;
        background: #ED3727;
        color: #fff;
        border: none; 
        margin-top: 10px;
    }
    .buyTour:hover {
        background: #c3291b;
    }
</style>