<script>
import { ref, onMounted } from 'vue';
import axios from 'axios';

export default {
    setup() {
        const sources = ref([]);
        const path = ref('');
        const title = ref('');
        const pathType = ref('');
        const libraryItem = ref('');
        const loading = ref(false);
        const sourceForm = ref('hidden');

        const createSource = async () => {
            try {
                const form = {
                    path: path.value,
                    title: title.value,
                    pathType: pathType.value,
                    libraryItem: libraryItem.value
                };

                const response = await axios.post('http://localhost:8081/api/sources', form);
                sources.value.push(response.data);

                path.value = '';
                title.value = '';
                pathType.value = '';
                libraryItem.value = '';

            } catch (error) {
                console.error('Error creating source:', error);
                alert('Unauthorized or server error');
            }
            sourceForm.value = 'hidden';
        };

        onMounted(async () => {
            loading.value = true;
            try {
                const token = localStorage.getItem('token');
                const response = await axios.get('http://localhost:8081/api/sources', {
                    headers: {
                        Authorization: `Bearer ${token}`
                    }
                });
                sources.value = response.data;
            } catch (error) {
                console.error('Error fetching sources:', error);
            } finally {
                loading.value = false;
            }
        });

       const updateSource = async (id) => {
        loading.value = true;
        try {
            await axios.put(
            `http://localhost:8081/api/sources/${id}`,
            {
                path: path.value,
                title: title.value,
                pathType: pathType.value,
                libraryItem: libraryItem.value
            },
            {
                headers: {
                Authorization: localStorage.getItem('token')
                }
            }
            );
        } catch (error) {
            console.error('Error updating source:', error);
        } finally {
            loading.value = false;
        }
        };

        const openForm = () => {
            sourceForm.value = 'visible';
            path.value = '';
            title.value = '';
            pathType.value = '';
            libraryItem.value = '';
        };

        const closeForm = () => {
            sourceForm.value = 'hidden';
        };

        return {
            sources,
            path,
            title,
            pathType,
            libraryItem,
            createSource,
            updateSource,
            openForm,
            closeForm,
            loading,
            sourceForm
        };
    }
};
</script>


<template>
    
    <div v-if="sources.length > 0">
        <h2>Sources</h2>
        <div v-if="loading" class="spinner"></div>
        <table>
            <thead>
                <tr>
                    <th>Title</th>
                    <th>Path</th>
                    <th>pathType</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="source in sources" :key="source.id">
                    <td>{{ source.title }}</td>
                    <td>{{ source.path }}</td>
                    <td>{{ source.pathType }}</td>
                    <td>{{ source.libraryItem }}</td>
                </tr>
            </tbody>
        </table>
    </div>
    
    <button @click="openForm">Create Source</button>
    
    <div :class="sourceForm">
        <button @click="closeForm">Close</button>
        <form @submit.prevent="createSource">
            <div>
                <label for="path">Path:</label>
                <input type="text" v-model="path" required />
            </div>
            <div>
                <label for="title">Title:</label>
                <input type="text" v-model="title" required />
            </div>
            <div>
                <label for="type">Type:</label>
                <select v-model="pathType" required>
                    <option value="" disabled>Select a type</option>
                    <option value="SOURCE">Main Source</option>
                    <option value="DOWNLOAD">Download</option>
                    <option value="EXTERNAL">External</option>
                </select>
            </div>
            <div>
                <label for="type">LibraryItem:</label>
                <select v-model="libraryItem" required>
                    <option value="" disabled>Select a type</option>
                    <option value="MOVIE">Movie</option>
                    <option value="MOVIE_RECORDS">Movie Tv Record</option>
                    <option value="TV_SHOW">Tv Show</option>
                    <option value="TV_SHOW_RECORDS">Tv Show Tv Record</option>
                    <option value="EBOOK">e-Books</option>
                    <option value="MUSIC">Music</option>
                    <option value="PHOTO">Photo</option>
                </select>
            </div>
            <button type="submit">Create Source</button>
        </form>
    </div>     
</template>

<style scoped>
td {
    text-align: left;
    padding: 8px;
    border-bottom: 1px solid #ddd;
}
</style>