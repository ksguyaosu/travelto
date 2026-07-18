<template>
    <div class="headerWrapper">
        <div class="headerText"><h1>Travel to Shambala</h1></div>
        <div class="buttonsContainter">
           <h2>Главная</h2>
           <h2>Направления</h2>
           <h2>Туры</h2>
           <h2>О нас</h2>
           <h2>Важная информация</h2>
           <h2 class="contactButton">Контакты</h2> 
        </div>
    </div>
</template>

<style scoped>

    .headerWrapper {
        position: fixed;
        width: 100vw;
        display: flex;
        justify-content: space-around;
        background: RGB(155, 0, 89);
        background: linear-gradient(90deg, rgba(155, 0, 89, 1) 0%, rgba(222, 0, 46, 1) 50%, rgba(255, 0, 1, 1) 100%);   
    }
    .headerText {
        color: #fff;
        cursor: pointer;
        font-size: 1em; 
    }
    .headerText:hover {
        color: #FFDB7B;
    }
    .buttonsContainter {
        display: flex;
        justify-content: space-between;
        gap: 1vw;
        height: fit-content;
    }
    .buttonsContainter {
        color: #fff;
    }
    .buttonsContainter h2 {
        font-size: 1em;        
        cursor: pointer;
        margin-top: 0.85em;
    }
    h2:hover {
        color: #FFDB7B;
    }
    .contactButton {
        color: #FFDB7B;
        border: 1px solid #FF6768;
        border-radius: 22%;
        padding-left: 10px;
        padding-right: 10px;
    }
    .contactButton:hover {
        color: #fff;
    }

</style>