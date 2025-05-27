<script setup>
import { ref, watch, onMounted } from 'vue';
import Afilasi from './components/Afilasi.vue';
import SSense from './components/SSense.vue';


var x = ref()
var x1 = ref()

function display_c() {
  setTimeout(display_ct, 1000);
}

function display_ct() {
  x.value = new Date();
  var month=x.value.getMonth()+1;
  var day=x.value.getDate();
  var year=x.value.getFullYear();
  var hour=x.value.getHours();
  var minute=x.value.getMinutes();
  var second=x.value.getSeconds();
  if(hour <10 ){hour='0'+hour;}
  if(minute <10 ) {minute='0' + minute; }
  if(second<10){second='0' + second;}
  if (month <10 ){month='0' + month;}
  if (day <10 ){day='0' + day;}
  if (month==="01"){month="JAN"}

    x1.value = hour + ":" + minute + ":" + second + " " + month + " " + day +  " " + year;
    display_c();
}

display_ct()

// 1. Reactive theme state
const isDarkMode = ref(false);

// 2. Detect system preference
const detectSystemTheme = () => {
 
  isDarkMode.value = window.matchMedia('(prefers-color-scheme: light)').matches;

};

// 3. Toggle function
const toggleColorScheme = () => {
  isDarkMode.value = !isDarkMode.value;
};

// 4. Update root classes when theme changes
watch(isDarkMode, (dark) => {
  const root = document.documentElement;
  root.classList.toggle('dark', dark);
  root.classList.toggle('light', !dark);
  root.style.setProperty('--filter', dark ? 'invert(1)' : 'invert(0)');
  root.style.setProperty('--link', dark ? 'invert(0)' : 'invert(1)');
  root.style.setProperty('--txtColor', dark ? '#2c3e50' : '#2c3e50');



});

// 5. Initialize theme on mount
onMounted(() => {
  detectSystemTheme();
  toggleColorScheme(); // Force initial update
});



</script>

<template>

  <header>

      <a  href="https://www.instagram.com/jas.offline/"> 
        <img alt="Offline Logo" class="logo" src="@/assets/jassy.jpg" height="25"/>
      </a>
      <h1 class="email">
        <a href="mailto: jesse@ssome.how" target="_blank" rel="noopener" data-v-f8cc7ac7="">@</a>
      </h1>

      
      <div class="aboutTimeWrapper">
        <h3 class="about">Jesse Katabarwa is a creative technologist, an art director, type designer working in the field of visual inter-arts. His work has been exhibited as part of the 100 beste plakate exhibition that took place in Austria, Switzerland and at the Kulturforum in Berlin. He's been awarded for best student work at the Weltformat 14 Plakatfestival in Luzern, Switzerland. His work has been published by multiple magazines such has Pica, Tunica, IDpure, HORT 20 years Comic and Mold Magazine. Some of his work has been screened at Centre Phi, Centre de Design and at la Cinémathèque Québécoise. During his time at SSENSE he was part of an highly creative and radical thinking team and realized projects at the frontier of technology, culture and fashion working with international clients such as David Chipperfield Architects. Worked on an array of activations from visual communication to wayfinding, rebranding, editorial and art direction. Selected clients include Arca, Reebok, Drake Scorpio Tour, Virgil Abloh, SSENSE and 032c.</h3>
        <h3 class="aboutPortrait">Jesse Katabarwa is a creative technologist, an art director, type designer working in the field of visual inter-arts. His work has been exhibited as part of the 100 beste plakate exhibition that took place in Austria, Switzerland and at the Kulturforum in Berlin.</h3>
          <div @click="toggleColorScheme" class="timeWrapper">
            <div class="darkMode">
              <svg  version="1.1" id="Layer_1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" x="0px" y="0px" viewBox="0 0 180 180" style="enable-background:new 0 0 180 180;" xml:space="preserve"> 
                <circle class="st0" cx="90" cy="90" r="41.9"/>
                <path class="st0" d="M18.2,81.4h5.2c3.3,0,6.1,2.7,6.1,6.1v5.2c0,3.3-2.7,6.1-6.1,6.1h-5.2c-3.3,0-6.1-2.7-6.1-6.1v-5.2
                C12.1,84.1,14.9,81.4,18.2,81.4z"/>
              <path class="st0" d="M156.6,81.4h5.2c3.3,0,6.1,2.7,6.1,6.1v5.2c0,3.3-2.7,6.1-6.1,6.1h-5.2c-3.3,0-6.1-2.7-6.1-6.1v-5.2
                C150.6,84.1,153.3,81.4,156.6,81.4z"/>
              <path class="st0" d="M40.6,28.4l7.5,7.5c2.9,2.9,2.9,7.5,0,10.3l-1.9,1.9c-2.9,2.9-7.5,2.9-10.3,0l-7.5-7.5c-2.9-2.9-2.9-7.5,0-10.3
                l1.9-1.9C33.2,25.5,37.8,25.5,40.6,28.4z"/>
              <path class="st0" d="M144.1,131.9l7.5,7.5c2.9,2.9,2.9,7.5,0,10.3l-1.9,1.9c-2.9,2.9-7.5,2.9-10.3,0l-7.5-7.5
                c-2.9-2.9-2.9-7.5,0-10.3l1.9-1.9C136.6,129,141.3,129,144.1,131.9z"/>
              <path class="st0" d="M98.6,18.2v5.2c0,3.3-2.7,6.1-6.1,6.1h-5.2c-3.3,0-6.1-2.7-6.1-6.1v-5.2c0-3.3,2.7-6.1,6.1-6.1h5.2
                C95.9,12.1,98.6,14.9,98.6,18.2z"/>
              <path class="st0" d="M98.6,156.6v5.2c0,3.3-2.7,6.1-6.1,6.1h-5.2c-3.3,0-6.1-2.7-6.1-6.1v-5.2c0-3.3,2.7-6.1,6.1-6.1h5.2
                C95.9,150.6,98.6,153.3,98.6,156.6z"/>
              <path class="st0" d="M151.6,40.6l-7.5,7.5c-2.9,2.9-7.5,2.9-10.3,0l-1.9-1.9c-2.9-2.9-2.9-7.5,0-10.3l7.5-7.5
                c2.9-2.9,7.5-2.9,10.3,0l1.9,1.9C154.5,33.2,154.5,37.8,151.6,40.6z"/>
              <path class="st0" d="M48.1,144.1l-7.5,7.5c-2.9,2.9-7.5,2.9-10.3,0l-1.9-1.9c-2.9-2.9-2.9-7.5,0-10.3l7.5-7.5
                c2.9-2.9,7.5-2.9,10.3,0l1.9,1.9C51,136.6,51,141.3,48.1,144.1z"/>
              </svg>
            </div>
            <div class="time">
              {{ x1 }}
            </div>

          </div>
     </div>
  </header>

  <main>

      <Afilasi />
      <SSense />

  </main>

</template>

<style>
main {
  position: relative;
}

	svg .st0{
    fill:var(--color-text);
    width:10px;
  }

  svg:hover .st0{
    fill:var(--txtColor);
    filter: invert(0);
  }

  .timeWrapper:hover{
  color: var(--txtColor);

  filter: var(--link);
}

.darkMode{
  width: 17px;
  height: 17px;
}

.logo{
  z-index: 5;
  cursor: pointer;
}

a:link .logo, a:active .logo, a:hover .logo, a:visited .logo {
  text-decoration: none;
}

  a .logo {
  cursor: pointer;
  position:fixed;
  top: 5px;
  left:5px;
  border-radius: 3px;
  filter: var(--filter);
  width: 30px;
  }

 .logo:hover {
filter: var(--link);
border: 1px solid white;

  }


.email a:link {
  position: fixed;
  z-index: 6;
  top:-8px;
  left: 45px;
  color: var(--color-text);
}

.email a:hover {
  text-decoration: underline;
  color: var(--txtColor);
  filter: var(--link);
}

h3 a:link {
  color: var(--color-text);
}

 h3 a:visited {
  text-decoration: none;
  color: var(--color-text);
}

 h3 a:hover  {
  text-decoration: underline;
  color: var(--txtColor);
  filter: var(--link);
}

 h3 a:active {
  text-decoration: underline;
  color: var(--color-text);
}

.about {
  position: relative;
  font-family: Helvetica, Arial, sans-serif ;
  line-height: 1.34;
  letter-spacing:1px;
  width:80vw;
}

.aboutPortrait {
  display: none;
}

.timeWrapper {
  cursor: pointer;
  display: flex;
  flex-direction: row;
  justify-content:end;
  align-items: center;
  position: absolute;
  top:5px;
  right:5px;
}




@media (orientation: portrait) {
    .about {
      display: none;
    }
    .timeWrapper {
      position: absolute;
    top: 0px;
    right: 5px;
    }
    .sunIcon {
      position: relative;

    }
    .email {
      position: fixed !important;
    }
    .aboutPortrait {
      width:80vw;
      display: block;
      position: relative;
      top:20px;
      left: 0px;
      font-family: Helvetica, Arial, sans-serif ;
      line-height: 1.34;
      letter-spacing:1px;
    }

    .email a:link {
      position: fixed !important;
      left:40px ;
      top:-8px;
    }
  }



  :root {
    --color-background: var(--vt-c-white);
  --color-background-soft: var(--vt-c-white-soft);
  --color-background-mute: var(--vt-c-white-mute);

  --color-border: var(--vt-c-divider-light-2);
  --color-border-hover: var(--vt-c-divider-light-1);

  --color-heading: var(--vt-c-text-light-1);
  --color-text: var(--vt-c-text-light-1);
}

:root.dark {
  --color-background: var(--vt-c-black);
    --color-background-soft: var(--vt-c-black-soft);
    --color-background-mute: var(--vt-c-black-mute);

    --color-border: var(--vt-c-divider-dark-2);
    --color-border-hover: var(--vt-c-divider-dark-1);

    --color-heading: var(--vt-c-text-dark-1);
    --color-text: var(--vt-c-text-dark-2);
    
}



.aboutTimeWrapper{
  background-color: var(--color-background);
  position: fixed;
z-index: 3;
  /* padding: 25px 5px 5px 50px */
  padding:  33px 0px 0px 43px ;
  top  : 0px;
  left  : 0px;
  width: 100vw;
  display: flex;
  flex-direction: row;
  justify-content: start;
  align-items: end;
  box-shadow:0px 20px 20px 20px var(--color-background);
}

</style>
