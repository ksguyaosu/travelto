<template>
    <div class="tourPlanContainer">
        <h1>Примерная схема маршрута</h1>
        <p>Ежедневный обзор того, что включает в себя тур</p>
        <div class="planListContainer">    
            
            <div class="planList">
                    <div class="greyLineContainer">
                        <div class="circle">
                            <span class="point">1</span>                        
                        </div>
                        <div class="greyLine"></div>
                    </div>
                      
                    
                    <div class="planListTitle">
                        <h1>Прибытие и ознакомление</h1>
                        <p>Прибытие и размещение в отеле. Вечером - приветственный ужин и ознакомительный инструктаж.</p>                        
                    </div>                 
            </div>
            
            <div class="planList">      
                    <div class="greyLineContainer">
                        <div class="circle">
                            <span class="point">2</span>
                        </div>
                        <div class="greyLine"></div>
                    </div>        
                      
                    <div class="planListTitle">
                        <h1>Первое посещение Храма</h1>                
                        <p>Посетите главный священный храм. Местный гид расскажет об истории, ритуалах и культурном значении.</p>
                    </div>
                    
            </div>
            <div class="planList">
               
                    <div class="greyLineContainer">
                        <div class="circle">
                            <span class="point">3</span>
                        </div>
                        <div class="greyLine"></div>
                    </div>     
                    <div class="planListTitle">
                        <h1>Пешее паломничество</h1>
                        <p>Пройдите по паломнической тропе между двумя священными местами. Совершите религиозную практику вместе с местными паломниками.</p>
                    </div>
            </div>
            <div class="planList">
               
                    <div class="greyLineContainer">
                        <div class="circle">
                            <span class="point">4</span>
                        </div>
                        <div class="greyLine"></div>
                    </div>     
                    <div class="planListTitle">
                        <h1>Духовные практики</h1>  
                        <p>Участвуйте в медитациях, песнопениях или молитвенных церемониях. Время для отдыха и личных размышлений.</p>   
                    </div>
            </div>
            <div class="planList">
                    <div class="greyLineContainer">
                        <div class="circle">
                            <span class="point">5</span>
                        </div>
                        <div class="greyLine"></div>
                    </div>       
                    <div class="planListTitle">
                        <h1>Путешествие в горы</h1>
                        <p>Поднимитесь к месту паломничества на большую высоту. По мере подъема открывающиеся виды приобретают все большее духовное значение.</p>
                    </div>
                   
            </div>
            <div class="planList">
                    <div class="circle">
                        <span class="point">6</span>
                    </div>                    
                    <div class="planListTitle">
                        <h1>Погружение в местную культуру</h1>
                        <p>Посетите местную общину, разделите трапезу и узнайте непосредственно от местных жителей об их религиозных традициях.</p>
                    </div>
            </div>
        </div>
    </div>
</template>

<style scoped>

    .tourPlanContainer {
        padding-top: 6vh;
        background: #F4F5F8;
       padding-bottom: 7vh;
    }
    .tourPlanContainer p {
        margin-top: 5px;
    }
    .planListContainer {
        width: 35vw;
    }
    .tourPlanContainer h1 {
        font-weight: 700;
    }
    .planList {
        display: flex;
        text-align: start;
        gap: 40px;
        margin-top: 4vh;
        min-height: 5vh;
    }
    .greyLine {
        width: 4px;
        height: 4vh;
        background: #DCDDE6;
        margin-top: 10px;
        margin-left: 22px;
    }
    .planList h1 {
        font-size: 1.1em;
    }
    .planList p {
        font-size: 0.9em;
        margin-top: 5px;
    }
    .circle {
        min-width: 50px;
        height: 50px;
        border-radius: 50%;
        background-color: #ED3727;
        display: flex;
        justify-content: center;
        align-items: center;
    }
    .point {
        color: #fff;
    }


</style>