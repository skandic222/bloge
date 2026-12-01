<template>
    <section id="menu">
        <!-- Actions -->
        <section>
            <ul class="actions vertical" v-if="!isUser">
                <AuthComponent :server="server" :successUser="successUser" />
                <RegisterComponent :server="server" :successUser="successUser" />
            </ul>

            <ul class="links" v-else>
                <li>
                    <a href="#" @click="changepage('PostPage')">
                        <h3>Add Post</h3>
                    </a>
                </li>
                <li>
                    <a href="#" @click="logout"><h3>Log Out</h3></a>
                </li>
            </ul>
        </section>
    </section>
</template>
<script>
import AuthComponent from './AuthComponent.vue';
import RegisterComponent from './RegisterComponent.vue';

export default {
    name: 'MenuComponent',
    props: ['server', 'isUser', 'successUser', 'logout', 'changepage'],
    components: {
        RegisterComponent,
        AuthComponent,
    },
};
</script>
