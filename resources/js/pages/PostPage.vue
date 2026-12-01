<template>
    <div id="main">
        <!-- Post -->
        <article class="post">
            <h1>{{ pageId ? 'Edit' : 'Add' }}Post</h1>
            <input type="text" v-model="name" placeholder="Post name" /><br />
            <p class="red" v-if="errors.name">
                {{ errors.name.join('. ') }}
            </p>
            <input type="text" v-model="subtitle" placeholder="Subtitle" /><br />
            <p class="red" v-if="errors.subtitle">
                {{ errors.subtitle.join('. ') }}
            </p>
            <input type="text" v-model="anons" placeholder="Anons" /><br />
            <p class="red" v-if="errors.anons">
                {{ errors.anons.join('. ') }}
            </p>
            <textarea v-model="content" placeholder="Post content"></textarea><br />
            <p class="red" v-if="errors.content">
                {{ errors.content.join('. ') }}
            </p>
            <input type="file" id="photo" /><br /><br />
            <p class="red" v-if="errors.photo">
                {{ errors.photo.join('. ') }}
            </p>
            <div v-if="pageId">
            <img :src="PUBLIC + photo" alt="">
            </div>
            <button type="button" @click="postadd" class="button big fit">{{ pageId ? 'Edit' : 'Add' }} Post</button>
        </article>
        
    </div>
</template>

<script>
export default {
    name: 'PostPage',
    props: ['server', 'changepage', 'pageId', 'PUBLIC'],
    data() {
        return {
            name: null,
            subtitle: null,
            anons: null,
            content: null,
            photo: null,
            errors: {},
        };
    },
    mounted() {
        if (this.pageId) {
            this.getpost();
        }
    },
    methods: {
        getpost() {
            this.server('post/' + this.pageId)
            .then((result) => {
                this.name = result.post.name;
                this.subtitle = result.post.subtitle;
                this.anons = result.post.anons;
                this.content = result.post.content;
                this.photo = result.post.photo;
            })
            .catch((error) => console.error(error));
        },
        postadd() {
            let formdata = new FormData();
            if (this.name) formdata.append('name', this.name);
            if (this.subtitle) formdata.append('subtitle', this.subtitle);
            if (this.anons) formdata.append('anons', this.anons);
            if (this.content) formdata.append('content', this.content);
            let photo = document.querySelector('#photo');
            if (photo.files[0]) {
                formdata.append('photo', photo.files[0]);
            }
            this.server(this.pageId ? 'postedit/' + this.pageId : 'postadd', 'POST', formdata)
                .then((result) => {
                    if (result.errors) {
                        this.errors = result.errors;
                    }

                    if (result.id) {
                        this.changepage('SinglePage', result.id);
                    }
                })
                .catch((error) => console.error(error));
        },
    },
};
</script>
