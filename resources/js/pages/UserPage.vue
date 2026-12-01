<template>
    <div id="main">
        <article class="post" v-for="value in posts" :key="value">
            <header>
                <div class="title">
                    <h2><a href="#">{{value.name}}</a></h2>
                    <p>{{value.subtitle}}</p>
                </div>
                <div class="meta">
                    <a href="#" class="author"><span class="name">{{value.user.name}}</span><img :src="PUBLIC + value.user.avatar" alt="" /></a>
                </div>
            </header>
            <a href="#" class="image featured"><img :src="PUBLIC + value.photo" alt="" /></a>
            <p>
                {{value.anons}}
            </p>
            <footer>
                <ul class="actions">
                    <li><a href="#" class="button big" @click.prevent="changepage('SinglePage', value.id)" >Continue Reading</a></li>
                </ul>
                <ul class="stats">
                    <li><a href="#" class="icon fa-heart">{{ value.likes_count }}</a></li>
                    <li><a href="#" class="icon fa-comment">{{ value.comments_count }}</a></li>
                </ul>
            </footer>
        </article>
    </div>
</template>
<script>
import SinglePage from './SinglePage.vue';

export default {
    name: 'UserPage',
    props: ['server', 'pageId', 'PUBLIC', 'changepage'],
    data() {
        return {
            posts: [],
        };
    },
    mounted() {
        this.postAvtor();
    },
    methods: {
        postAvtor() {
            this.server('postAvtor/' + this.pageId)
                    .then((result) => {
                    this.posts = result;
                })
            .catch((error) => console.error(error));
        },
    },
};
</script>
