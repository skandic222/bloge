<template>
    <li><h3>Login</h3></li>
    <li>
        <input type="text" v-model="username" placeholder="Username" /><br />
        <p class="red" v-if="errors.username">
            {{ errors.username.join('. ') }}
        </p>
        <input type="password" v-model="password" placeholder="Password" /><br />
        <p class="red" v-if="errors.password">
            {{ errors.password.join('. ') }}
        </p>
        <button type="button" class="button big fit" @click="login">login</button>
    </li>
</template>
<script>
export default {
    name: 'AuthComponent',
    props: ['server', 'successUser'],
    data() {
        return {
            username: null,
            password: null,
            errors: {},
        };
    },
    methods: {
        login() {
            let formdata = new FormData();
            if (this.username) formdata.append('username', this.username);
            if (this.password) formdata.append('password', this.password);

            this.server('login', 'POST', formdata)
                .then((result) => {
                    if (result.errors) {
                        this.errors = result.errors;
                    }
                    if (result.token) {
                        this.successUser(result.token);
                    }
                })
                .catch((error) => console.error(error));
        },
    },
};
</script>
