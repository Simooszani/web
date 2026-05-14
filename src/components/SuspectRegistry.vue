<script>
export default {
    data() {
        return {
            lista:[],
            ujSuspect: {
                name: "",
                danger_level: ""
            }
        }
    },
    methods: {
        rogzites() {
            fetch('http://127.0.0.1:8000/api/suspects', {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(this.ujSuspect)
            })
                .then(response => console.log(response))
                .then(()=>this.lekeres())

        },
        lekeres(){
            fetch('http://127.0.0.1:8000/api/suspects')
            .then(response => response.json())
            .then(data => this.lista = data.data)
        }
    },
    mounted(){
        this.lekeres();
    }
}
</script>

<template>
        <div class="container-lg">
            <h2 class="text-warning mt-4">Gyanúsítottak nyílvántartása</h2>
            <div class="card">
                <div class="card-body">
                    <form>
                        <div class="row g-3">
                            <div class="col-7">
                                <input type="text" class="form-control" v-model="ujSuspect.name">
                            </div>
                            <div class="col">
                                <select class="form-select" aria-label="Default select example"
                                    v-model="ujSuspect.danger_level">
                                    <option selected>Veszélyességi szint</option>
                                    <option value="Nagy">Nagy</option>
                                    <option value="Közepes">Közepes</option>
                                    <option value="Kicsi">Kicsi</option>
                                </select>
                            </div>
                            <div class="col">
                                <button class="btn btn-warning w-100" @click="rogzites()">Rögzítés</button>
                            </div>
                        </div>
                    </form>
                </div>
            </div>

            <ul class="list-group mt-4" >
            <li class="list-group-item"><div class="row">
                <div class="col">
                    ID
                </div>
                <div class="col">
                    NÉV
                </div>
                <div class="col">
                    VESZÉLYESSÉGI SZINT
                </div>
            </div></li>
  <li class="list-group-item" v-for="item in lista" :key="item.id">
    <div class="row">
        <div class="col">
            <p :class='{
            "text-danger":item.danger_level == "Nagy", active:true
            }'>
                {{ item.id }}
            </p>
            
        </div>
        <div class="col">
           <p :class='{
            "text-danger":item.danger_level == "Nagy", active:true}'>{{ item.name }}</p> 
        </div>
        <div class="col">
           <p :class='{
            "text-danger":item.danger_level == "Nagy", active:true}'>
                {{ item.danger_level }}
           </p> 
        </div>
    </div>
  </li>
</ul>
</div>



</template>