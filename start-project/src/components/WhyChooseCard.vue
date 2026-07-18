<template>
    <div class="cardContainer">
        <div class="cardWrapper red">
            <h1> Духовная глубина </h1>
            <p> Больше, чем осмотр достопримечательностей — подлинные духовные переживания и медитативные практики </p>
        </div>
        <div class="cardWrapper greeen">
            <h1> Культурное Почтение </h1>
            <p> Больше, чем осмотр достопримечательностей — подлинные духовные переживания и медитативные практики </p>
        </div>
        <div class="cardWrapper blue">
            <h1> Надежная логистика </h1>
            <p> Опытные гиды, качественное размещение и организованный транспорт</p>
        </div>
        <div class="cardWrapper purple">
            <h1> Местный опыт </h1>
            <p> Гиды-носители языка, обладающие глубокими знаниями регионов, истории и духовного значения </p>
        </div>
    </div>
</template>

<style scoped>
    .cardContainer {
        display: flex;
        gap: 25px;
        padding-top: 4vh;
    }
    .cardWrapper {
        width: 18vw;
        height: 20vh;
        padding: 15px;
        border-radius: 15px;
        background: #fff;
    }
    .cardWrapper:hover {
        box-shadow: 2px 2px 2px 2px rgb(0 0 0 / 20%);
    }
    .cardWrapper h1 {
        font-size: 1.1em;
        font-weight: 700;
    }
    .cardWrapper p {
        font-size: 0.9em;
        margin-top: 5px;
    }
    .red {
        border: 4px solid #F54800;
    }
    .greeen {
        border: 4px solid #01A63F;
    }
    .blue {
        border: 4px solid #155DFD;
    }
    .purple {
        border: 4px solid #9810FA;
    }
</style>