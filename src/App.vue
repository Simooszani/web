<script>
import SuspectRegistry from "./components/SuspectRegistry.vue";
import CaseList from "./components/CaseList.vue";
export default {
  components:{
    SuspectRegistry,
    CaseList
  },
  data(){
    return{
      currentPage:"CaseList",
    }
  }
}
</script>

<template>
<nav class="navbar navbar-dark bg-dark navbar-expand-lg border-bottom  border-warning">
  <div class="container d-flex justify-content-around">
    <a class="navbar-brand text-warning" href="#">🕵️ Noir Nyomozó iroda</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavDropdown" aria-controls="navbarNavDropdown" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse justify-content-end" id="navbarNavDropdown">
      <ul class="navbar-nav">
        <li class="nav-item">
          <a class="nav-link active" aria-current="page" href="#" @click="currentPage='CaseList'">Akták</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#" @click="currentPage='SuspectRegistry'">Gyanúsítottak</a>
        </li>
      </ul>
    </div>
  </div>
</nav>

<div class="container-lg w-100">
  <component :is="currentPage"></component>
</div>
</template>

<style>
    body{
      font-family: 'Times New Roman', Times, serif;
    }
</style>
