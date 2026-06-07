<script setup>
import { ref, computed } from 'vue'

const time = ref(15);
let ergebnis1 = 0;
let ergebnis2 = 0;
let ergebnis3 = 0;
let ergebnis4 = 0;

const zeit_erde = computed(() => {
  ergebnis1 = Math.sqrt((time.value * 2) / 9.81);
  ergebnis1 = ergebnis1.toFixed(2);
  return ergebnis1;
});
const zeit_mond = computed(() => {
  ergebnis2 = Math.sqrt((time.value * 2) / 1.62);
  ergebnis2 = ergebnis2.toFixed(2);
  return ergebnis2;
});
const zeit_mars = computed(() => {
  ergebnis3 = Math.sqrt((time.value * 2) / 3.69);
  ergebnis3 = ergebnis3.toFixed(2);
  return ergebnis3;
});
const zeit_jupi = computed(() => {
  ergebnis4 = Math.sqrt((time.value * 2) / 24.79);
  ergebnis4 = ergebnis4.toFixed(2);
  return ergebnis4;
});

</script>

<template>
    <div class="box">
      <h3>Du lässt ein Handy aus 15 Metern höhe fallen.</h3>
      <p>Hier die Fallgeschwindigkeit:</p>
      <b>Auf der Erde:</b>
      <p>{{ zeit_erde }} s</p>
      <br />
      <b>Auf dem Mond:</b>
      <p>{{ zeit_mond }} s</p>
      <br />
      <b>Auf dem Mars:</b>
      <p>{{ zeit_mars }} s</p>
      <br />
      <b>Auf dem Jupiter:</b>
      <p>{{ zeit_jupi }} s</p>
    </div>


    <div class="video">
      <iframe 
      src="https://www.youtube.com/embed/Urdlvw0SSEc?list=RDUrdlvw0SSEc&start_radio=1"
      width="380" 
      height="290"
      >

      </iframe>
    </div>

  <br>

  <footer>
    Precious stone crystal gemstone Icon by Yaicon on <a
      href="https://icon-icons.com/authors/1220-yaicon">Icon-Icons.com</a>
  </footer>

</template>

<style>
body {
  background-color: rgb(31, 165, 182);
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
}

.box {
  margin-left: 10%;
  margin-top: 5%;
}

.video {
  margin-left: 10%;
  margin-top: 1%;
  width: 500px;
  height: 500px;
}

footer {
  font-size: small;
}
</style>
