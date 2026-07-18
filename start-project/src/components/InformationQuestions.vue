<script>
    export default {
        props: ['item'],
        methods: {
            openTabButton () {
                console.log(this.item.title);
                
            }
        }
    }
</script>

<template>
    <div class="questWrapper" v-for="item in item">
        <div class="questTitle">
            <h1></h1>
            <button class="clickButton" @click="openTabButton">click</button>
        </div>
        
        <p>{{ item.id }}</p>
    </div>
</template>

<style>
    .questWrapper {
        display: block;
        text-align: start;
        padding: 15px;
        border: 2px solid #DCDEE7;
        width: 40vw;
    }
</style>