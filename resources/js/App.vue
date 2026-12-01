<template>
    <div id="wrapper">
        <HeaderComponent :changepage="changepage" :user="user" :isUser="isUser" :PUBLIC="PUBLIC" />
        <MenuComponent :changepage="changepage" :server="server" :isUser="isUser" :successUser="successUser" :logout="logout" />
        <template v-if="isLoad">
        <HomePage v-if="page == 'HomePage'" :server="server" :PUBLIC="PUBLIC" :changepage="changepage" />
        <PostPage v-if="page == 'PostPage'" :server="server" :changepage="changepage" :pageId="pageId" :PUBLIC="PUBLIC" />
        <SinglePage v-if="page == 'SinglePage'" :server="server" :pageId="pageId" :PUBLIC="PUBLIC" :changepage="changepage" :isUser="isUser" />
        <UserPage v-if="page == 'UserPage'" :server="server" :pageId="pageId" :PUBLIC="PUBLIC" :changepage="changepage" />
        </template>
        <template v-else>
            <p>Загрузка....</p>
        </template>
    </div>
    <FooterComponent />
</template>

<script>
import FooterComponent from './components/FooterComponent.vue';
import HeaderComponent from './components/HeaderComponent.vue';
import MenuComponent from './components/MenuComponent.vue';
import HomePage from './pages/HomePage.vue';
import PostPage from './pages/PostPage.vue';
import SinglePage from './pages/SinglePage.vue';
import UserPage from './pages/UserPage.vue';

export default {
    name: 'App',
    data() {
        return {
            page: localStorage.getItem('page') || 'HomePage',
            pageId: localStorage.getItem('pageId') || 'pageId',
            API: 'http://127.0.0.1:8000/api/',
            PUBLIC: 'http://127.0.0.1:8000/storage/',
            isUser: false,
            user: {},
            isLoad: false,
        };
    },
    components: {
        HeaderComponent,
        MenuComponent,
        FooterComponent,
        HomePage,
        PostPage,
        SinglePage,
        UserPage,
    },
    mounted() {
        if (localStorage.getItem('token')) {
            this.getUser();
        }else{
            this.isLoad = true;
        }
    },
    methods: {
        changepage(page, pageId = null) {
            this.page = page;
            this.pageId = pageId;
            localStorage.setItem("page", page);
            localStorage.setItem("pageId", pageId);
        },
        getUser() {
            this.server('user')
                .then((result) => {
                    this.user = result;
                    this.isUser = true;
                    this.isLoad = true;
                })
                .catch((error) => console.log('error', error));
        },
        successUser(token) {
            localStorage.setItem('token', token);
            this.isUser = true;
            this.getUser();
        },
        logout() {
            localStorage.removeItem('token');
            this.user = {};
            this.isUser = false;
            this.isLoad = true;
        },
        async server(route, method = 'GET', formdata = null) {
            let myHeaders = new Headers();
            myHeaders.append('Accept', 'application/json');
            if (localStorage.getItem('token')) {
                myHeaders.append('Authorization', 'Bearer ' + localStorage.getItem('token'));
            }

            //let formdata = new FormData();
            //formdata.append('email', 'wqwq');
            //formdata.append('password', 'wqwq');

            let requestOptions = {
                method: method,
                headers: myHeaders,
                redirect: 'follow',
            };
            if (method != 'GET') {
                requestOptions.body = formdata;
            }

            return await fetch(this.API + route, requestOptions).then((response) => {
                if (response.status == 401) {
                    this.logout();
                }
                return response.json();
            });
            //.then((result) => console.log(result))
            //.catch((error) => console.error(error));
        },
    },
};
</script>
