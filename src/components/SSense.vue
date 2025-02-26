<script setup>
import {ref} from 'vue';
  

const clipPathStyle = ref({});
const imgClicks = ref(0);

const updateClipPathStyle = (e) => {
  // Get mouse position relative to viewport

  const element = e.currentTarget;
  const rect = element.getBoundingClientRect();
  const x = e.clientX - rect.left; // X relative to element
  const y = e.clientY - rect.top;  // Y relative to element

  // Set Y offset as percentage of window height
  const offsetPercentage = 130; // 25% of window height
  const offsetY = (offsetPercentage / 100) * window.innerHeight;

  clipPathStyle.value = {
    clipPath: `circle(100px at ${x}px ${y - offsetY}px)`
  };
};

function removeClipPath() {
  clipPathStyle.value = ""
}

function counter() {

  imgClicks.value++
console.log(imgClicks.value)
  if (imgClicks.value === 3) {
      imgClicks.value = 0
  }
}

function getImageUrl(name) {
  return new URL(`../assets/${name}.jpg`, import.meta.url).href
  } 


 
 


const imgStylingObject = {width: "66.5vw", height: "60vh", position: "absolute",
                          top: "130vh", left: "35px", 
                          overflow: "hidden", objectFit: "cover"}

const imgStylingObject2 = {width: "66.5vw", height: "60vh", position: "absolute",
                          top: "130vh", left: "35px", mixBlendMode: 'difference', 
                          overflow: "hidden", objectFit: "cover"}
const coverImgs = ref({ssense:["SSENSE-arca-Cover","SSENSE-margiela","SSENSE-arcadia","SSENSE-arca-Cover"]}) 
const ssenseH3 = {position: "fixed", bottom: "5px", left: "67vw", lineHeight: 1.14, fontSize: "12px",
paddingLeft:"35px", marginLeft:"5px"}
 
  

</script>
<template>
    <div class="coverImg" 
    @mousemove="updateClipPathStyle"
    @mouseleave="removeClipPath"
    >
    
      <img :style=imgStylingObject :src=getImageUrl(coverImgs.ssense[imgClicks+1]) />
      <img @click=counter() :style="[imgStylingObject2, clipPathStyle]" :src=getImageUrl(coverImgs.ssense[imgClicks])  />

    </div>
    <h3 :style="ssenseH3">
        SSENSE signage developed during the rebranding of the company under the tutorship of Director Eric Hu and Art Director Matthew Tsang. More to see at
        <a href="https://j-uk.art" target="_blank" rel="noopener">j-uk.art</a>
      </h3>
</template>





