<template>
    <div id="main" v-if="post">
        <article class="post">
            <header>
                <div class="title">
                    <h2>
                        <a href="#">{{ post.name }}</a>
                    </h2>
                    <p>{{ post.subtitle }}</p>
                </div>
                <div class="meta">
                    <time class="published"></time>
                    <a href="#" @click.prevent="changepage('UserPage', post.user_id)" class="author"
                        ><span class="name">{{ post.user.name }}</span
                        ><img :src="PUBLIC + post.user.avatar" alt=""
                    /></a>
                </div>
            </header>
            <span class="image featured"><img :src="PUBLIC + post.photo" alt="" /></span>
            <p>
                {{ post.anons }}
            </p>
            <p>
                {{ post.content }}
            </p>
            <footer>
                <ul class="stats">
                    <li v-if="isAdmin"><a href="#" @click.prevent="changepage('PostPage', post.id)">Edit</a></li>
                    <li v-if="isAdmin"><a href="#" class="red">Delete</a></li>
                    <li v-if="isAdmin"><a href="#" class="red">Blocked</a></li>
                    <li>
                        <a href="#" @click.prevent="Like" class="icon fa-heart" :class="{liked: isLike}" >{{ post.likes_count }}</a>
                    </li>
                    <li>
                        <a href="#comments" class="icon fa-comment">{{ post.comments_count }}</a>
                    </li>
                </ul>
            </footer>
        </article>

        <!-- Comments -->
        <div class="post" id="comments">
            <section class="comments" v-if="isUser">
                <h3>Comments</h3>
                <div>
                    <input type="text" v-model="comment" /><br />
                    <p class="red" v-if="errors.comment">
                        {{ errors.comment.join('. ') }}
                    </p>
                    <button type="button" @click="addcomment" class="button big fit">com</button>
                </div>
            </section>
            <article class="comment" v-for="value in comments">
                <div class="comment-autor">
                    <a href="#"><img :src="PUBLIC + value.user.avatar" @click.prevent="changepage('UserPage', value.user_id)" /></a>
                    <a href="#" @click.prevent="changepage('UserPage', value.user_id)">{{ value.user.name }}</a>
                </div>
                <p>{{ value.comment }}</p>
            </article>
        </div>
    </div>
</template>

<script>
export default {
    name: 'SinglePage',
    props: ['server', 'pageId', 'PUBLIC', 'changepage', 'isUser'],
    data() {
        return {
            post: null,
            comments: [],
            comment: null,
            errors: {},
            isAdmin: false,
            isLike: false,
        };
    },
    mounted() {
        this.getpost();
    },
    methods: {
        Like() {
            if(!this.isUser){
                alert('не зарегитсрирован');
            } else {
            this.server('like/' + this.pageId)
                .then((result) => {
                    console.log(result);
                    this.post.likes_count = result.like_count; 
                    this.isLike = result.isLike;

                })
                .catch((error) => console.error(error));
            }
        },
        getpost() {
            console.log(this.isUser);

            this.server((this.isUser ? 'postUser/' : 'post/') + this.pageId)
                .then((result) => {
                    this.post = result.post;
                    this.comments = result.comments;
                    this.isAdmin = result.isAdmin;
                    this.isLike = result.isLike;
                    console.log(result);

                })
                .catch((error) => console.error(error));
        },
        addcomment() {
            let formdata = new FormData();
            if (this.comment) formdata.append('comment', this.comment);
            this.server('comment/' + this.pageId, 'POST', formdata)
                .then((result) => {
                    if (result.errors) {
                        this.errors = result.errors;
                    } else {
                        this.getpost();
                    }
                })
                .catch((error) => console.error(error));
        },
    },
};
</script>
