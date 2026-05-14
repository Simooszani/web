<script>
export default{
    data(){
        return{
            lista:[]
        }
    },
    methods:{
        lekeres(){
            fetch('http://127.0.0.1:8000/api/cases')
            .then(response=>response.json())
            .then(data => this.lista = data.data)
        },
        frissites(id){
            fetch(`http://127.0.0.1:8000/api/cases/${id}`,{
                method:"PUT",
                headers:{"Content-Type": "application/json"},
                body:id
            })
            .then(response => console.log(response))
            .then(() => this.lekeres())
        }
    },
    mounted(){
        this.lekeres();
    }
}
</script>

<template>
    <h2 class="mt-4 text-warning">Folyamatban lévő bűnügyi akták</h2>
    <div class="row mt-4">
        <div class="col-3 mb-4" v-for="item in lista" :key="item.id">
            <div class="card w-100 h-100" >
  <div class="card-body pb-5">
    <h5 class="card-title text-warning">{{ item.title}}</h5>
    <p class="card-text">{{ item.description }}
    </p>
    <button :class='{"btn btn-warning position-absolute bottom-0 end-0 mb-3 me-3":item.is_solved == 0, "active":true,
        "badge text-bg-success position-absolute bottom-0 end-0 mb-3 me-3":item.is_solved == 1,"active":true
    }' @click="frissites(item.id)">Ügy lezárása</button>
  </div>
</div>
        </div>
    </div>
</template>

<style>
</style>