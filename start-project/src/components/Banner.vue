<template>
    <div class="bannerWrapper">
        <img src="../assets/mountain.png" alt="" style="height: 25vh ; padding-top: 7vh; margin-bottom: -5vh;"> 
        <div class="center">
            
            <h1>Паломнические туры в Азию</h1>
            <h2>Откройте для себя духовно значимые путешествия к самым священным местам Азии <br> с опытными гидами и уважительными спутниками.</h2>
            <div class="bannerButtons">
                
                <button class="toursButton">Подобрать тур</button>
                <button class="contactButton">Связь с нами</button>
            </div>
            <h3>✓ Опытные гиды ✓ Небольшие группы ✓ Индивидуальные маршруты</h3>
        </div>
    </div>
        
</template>

<style scoped>
    .bannerWrapper {        
        /* text-align: center;  */
       /* color: #fff; */
        background-image: url('../assets/photo1.jpg');
        background-color: rgba(0, 0, 0, 0.55);
        background-blend-mode: darken;
        background-position: bottom;
        background-size: 100% 100%;
        height: 70vh;
        user-select: none;
    }
    .center {
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
        height: 55vh;
        color: #fff;
    }
    .center h1 {
        font-size: 5em;
    }
    .center h2 {
        font-size: 1.5em;    
    }
    .center h3 {
        font-size: 1.3em;
    }
    .bannerButtons {
        padding: 20px;
    }
    .bannerButtons button {
        padding: 0.8vw;
        margin: 0.5vw;       
        cursor: pointer;
        border-radius: 7px;
        /* border: none; */
        outline: none;
        text-decoration: none;
        font-size: 1.3em;
    }
    .toursButton {
        background: #ED3727;
        color: #fff;
        border: none; 
    }
    .toursButton:hover {
        background: #c3291b;
    }
    .contactButton {
        background-color: rgba(255, 255, 255, 0);
        color: #fff;
        border: 1px solid #fff;
    }
    .contactButton:hover {
        background-color: rgba(255, 255, 255, 0.1);
    }
</style>