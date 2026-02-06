<script setup>
useHead({
  link: [
    {
    rel:"stylesheet",
    href:"https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
    }
  ],
  script:[
    {
      src:"https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
    }
  ]
})


</script>

<template>
    <div>
        <h1>
            test Nuxt with firebase
        </h1>

        <div v-if="user">
            <p>hi {{ user.email }}</p>
            <button @click="logout">logout</button>
        </div>


        <div v-else>
            <h2>เข้าสู้ระบบ</h2>
            <input v-model="email" type="email" placeholder="อีเมล"></input>

        </div>
    </div>
</template>