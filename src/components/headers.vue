<template>
    <div class="head">
    
       <p class="name">UBUMWE Hotel</p>
       <div class="links">
        <router-link to="/"><button class="button">Home</button></router-link>
        
        <router-link to="/register"><button class="button">Register</button></router-link>
        <router-link to="/About"><button class="button">About</button></router-link>
       <a href="#about"><router-link to="/contact"><button class="button">Contact</button></router-link></a>
        <router-view/>
       </div>
    </div>
</template>
<style scoped>

.head{
    left: 0px;
    top: 5px;
    right: 0px;
    height: 60px;
    border-bottom: 1px solid black;
    width: 1200px;
}
.links{
    position: absolute;
    left: 600px;
    top: 30px;
    right: 700px;
    display: flex ;
    flex-direction: row;
    
    width: 200px;
}
.button{
    width: 100px;
    height: 40px;
    border: none;
    background-color: white;
    color: rgb(30, 202, 233);
    font-variant: small-caps;
    font-weight: 600;

}
.button:hover{
    background-color:rgba(61, 61, 61, 0.039);
}
.name{
    padding-left: 10px;
    background-color: white;
    color:rgb(30, 202, 233);
    font-size: 50px;
    font-weight: bolder;
    
    letter-spacing: 2px;
}
.log{
    text-shadow: none;
}
</style>