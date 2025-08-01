<template>
    <div class="ComponentEx">
        <h1 v-if="isVisible">
            {{ message }}
        </h1>
        <button @click="sayHola">Cambia</button>
        <input v-model="message">
        <ul>
            <li v-for="item in list" :key="item.id">{{ item.text }}</li>
        </ul>
    </div>
</template>


<script>
export default{
    name: 'ComponentEx',
    data () {
        return{
            message: 'Hello World with vue West Side!!!',
            isVisible: true,
            list: [
                {id: 1, test:'First'},
                {id: 2, test:'Second'},
                {id: 3, test:'Third'}
            ]
        }
    },
    methods :{
        toggleVis(){
            this.isVisible = !this.isVisible;
        },
        sayHola(){
            alert("West Side");
        }
    }
}
</script>