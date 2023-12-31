<template>
  <header>
    <div style="" class="wrapper">
    <!-- arca -->
      <div class="imgContainer" @mousemove="updateClipPathStyle">
        <img :style="[imgStyling]" src="./assets/ARCA.jpeg" 
        />
        <img :style="[clipPathStyle,imgStyling,imgFilter]" 
        src="./assets/Screen-Shot-2021-10-04-at-18.00.40.png" 
        />
      </div>
      

      <!-- <div class="cursor" :style="cursorStyle"></div> -->

      <!-- <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
      </nav> -->
    </div>
  </header>

  <!-- <RouterView /> -->
</template>
create circle svg at each mousehover event?
<script setup>
import { ref, computed, onMounted } from 'vue';
// import { RouterLink, RouterView } from 'vue-router'

const imgStyling = ({width:'100vw'})
const imgFilter = ({mixBlendMode: 'difference'})
const clipPathStyle = ref({})

const updateClipPathStyle = (e) => {
  const x = e.clientX;
  const y = e.clientY;
  console.log(clipPathStyle.value, "clippathvalue")
  clipPathStyle.value = {
    clipPath: `circle(100px at ${x}px ${y}px`
  };

};



</script>



<style scoped>

/* .cursor {
  position: fixed;
  border-radius: 50%;
  pointer-events: none; 
  mix-blend-mode: difference;
} */

/* .controls {
  position: fixed;
  bottom: 10px;
  left: 10px;
} */

.imgContainer {
  position: relative;
}

img {
  position: absolute;
  top: 50px;
  left: 50px;
}

.wrapper {
  position:relative;
}
</style>
