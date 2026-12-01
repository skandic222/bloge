<template>
    <article class="post">
        <header>
                <div class="title">
                    <h2><a href="#" @click.prevent="changepage('SinglePage', post.id)" >{{post.name}}</a></h2>
                    <p>{{post.subtitle}}</p>
                </div>
                <div class="meta">
                    <a href="#" class="author" @click.prevent="changepage('SinglePage', post.id)" ><span class="name">{{post.user.name}}</span><img :src="PUBLIC + post.user.avatar" alt="" /></a>
                </div>
            </header>
            <a href="#" class="image featured" @click.prevent="changepage('SinglePage', post.id)" ><img :src="PUBLIC + post.photo" alt="" /></a>
            <p>
                {{post.anons}}
            </p>
            <footer>
                <ul class="actions">
                    <li><a href="#" class="button big" @click.prevent="changepage('SinglePage', post.id)" >Continue Reading</a></li>
                </ul>
                <ul class="stats">
                    <li><a href="#" class="icon fa-heart">{{ post.likes_count }}</a></li>
                    <li><a href="#" class="icon fa-comment">{{ post.comments_count }}</a></li>
                </ul>
            </footer>
    </article>
</template>
<script>
export default {
    props: ["post", "PUBLIC", "changepage"],
    name: 'PostComponent',
};
</script>
