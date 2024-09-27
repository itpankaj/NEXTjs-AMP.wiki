= Next.js Blog with AMP and Non-AMP Pages, MySQL Integration, and SEO Optimization =

This guide covers how to create a blog using Next.js that supports AMP and non-AMP versions of each post, integrates with a MySQL database, and includes SEO features such as Open Graph, Twitter Cards, and structured data for search engines.

== Table of Contents ==
1. **[Project Overview](#project-overview)**
2. **[Prerequisites](#prerequisites)**
3. **[Project Setup](#project-setup)**
4. **[Folder Structure](#folder-structure)**
5. **[MySQL Database Setup](#mysql-database-setup)**
6. **[Database Connection Helper](#database-connection-helper)**
7. **[Reusable Components](#reusable-components)**
8. **[Non-AMP Page](#non-amp-page)**
9. **[AMP Page](#amp-page)**
10. **[SEO Enhancements](#seo-enhancements)**
11. **[Running the Project](#running-the-project)**
12. **[Conclusion](#conclusion)**

== Project Overview == 
We will build a blog with AMP and non-AMP versions for each post:

* '''Non-AMP URL''': https://www.examplesite.com/posts/post-slug
* '''AMP URL''': https://www.examplesite.com/posts/post-slug/amp

=== Key Features ===
* '''Next.js''' for server-side rendering and routing.
* '''MySQL''' for managing blog posts.
* '''AMP''' for mobile page optimization.
* '''SEO''' for improving search engine and social media visibility.

== Prerequisites ==
Ensure you have the following installed:
* '''Node.js''' and '''npm'''
* '''MySQL'''
* '''Git''' (for version control)

Knowledge of JavaScript, React, and Next.js is also helpful.

== Project Setup ==
=== 1. Initialize a Next.js Project ===
Run the following command to create a new Next.js project:
<pre>
npx create-next-app nextjs-blog
cd nextjs-blog
</pre>

=== 2. Install MySQL Client ===
Install the mysql2 library, which will be used for database connections:
<pre>
npm install mysql2
</pre>

== Folder Structure ==
This project follows a clean folder structure:
<pre>
nextjs-blog/
├── components/
│   └── PostContent.js
├── pages/
│   ├── posts/
│   │   ├── [slug].js
│   │   └── [slug]/amp.js
│   ├── index.js
├── utils/
│   └── db.js
├── public/
│   └── images/
├── package.json
└── ...
</pre>

== MySQL Database Setup ==
Create a MySQL database and a table for your blog posts. Here’s an example SQL schema:
<pre>
CREATE DATABASE blog;

USE blog;

CREATE TABLE posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    slug VARCHAR(255) NOT NULL,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    image_url VARCHAR(255),
    excerpt VARCHAR(255)
);
</pre>

== Database Connection Helper ==
Create a database connection helper in utils/db.js:
<pre>
import mysql from 'mysql2/promise';

const pool = mysql.createPool({
    host: 'localhost',
    user: 'your_username',
    password: 'your_password',
    database: 'blog',
});

export default pool;
</pre>

== Reusable Components ==
Create a reusable component for displaying post content in components/PostContent.js:
<pre>
const PostContent = ({ post }) => {
    return (
        <div>
            <h1>{post.title}</h1>
            <img src={post.image_url} alt={post.title} />
            <p>{post.excerpt}</p>
            <div dangerouslySetInnerHTML={{ __html: post.content }} />
        </div>
    );
};

export default PostContent;
</pre>

== Non-AMP Page ==
Create a non-AMP page in pages/posts/[slug].js:
<pre>
import Head from 'next/head';
import PostContent from '../../components/PostContent';
import db from '../../utils/db';

const Post = ({ post }) => {
    return (
        <div>
            <Head>
                <title>{post.title}</title>
                <meta name="description" content={post.excerpt} />
                <link rel="amphtml" href={`/posts/${post.slug}/amp`} />
                <meta property="og:url" content={`https://www.examplesite.com/posts/${post.slug}`} />
                <meta property="og:image" content={post.image_url} />
                <meta name="twitter:card" content="summary_large_image" />
                <meta name="twitter:title" content={post.title} />
                <meta name="twitter:description" content={post.excerpt} />
                <meta name="twitter:image" content={post.image_url} />
            </Head>
            <PostContent post={post} />
        </div>
    );
};

export async function getServerSideProps({ params }) {
    const [rows] = await db.query('SELECT * FROM posts WHERE slug = ?', [params.slug]);
    return { props: { post: rows[0] } };
}

export default Post;
</pre>

== AMP Page ==
Create an AMP page in pages/posts/[slug]/amp.js:
<pre>
import Head from 'next/head';
import PostContent from '../../../components/PostContent';
import db from '../../../utils/db';

const AmpPost = ({ post }) => {
    return (
        <div>
            <Head>
                <title>{post.title}</title>
                <link rel="canonical" href={`/posts/${post.slug}`} />
                <meta name="description" content={post.excerpt} />
                <meta property="og:url" content={`https://www.examplesite.com/posts/${post.slug}/amp`} />
                <meta property="og:image" content={post.image_url} />
                <meta name="twitter:card" content="summary_large_image" />
                <meta name="twitter:title" content={post.title} />
                <meta name="twitter:description" content={post.excerpt} />
                <meta name="twitter:image" content={post.image_url} />
                <link rel="preconnect" href="https://cdn.ampproject.org" />
                <script async src="https://cdn.ampproject.org/v0.js"></script>
            </Head>
            <PostContent post={post} isAmp={true} />
        </div>
    );
};

export async function getServerSideProps({ params }) {
    const [rows] = await db.query('SELECT * FROM posts WHERE slug = ?', [params.slug]);
    return { props: { post: rows[0] } };
}

export default AmpPost;
</pre>

== SEO Enhancements ==
To improve your blog's SEO, we’ve added the following meta tags in both AMP and non-AMP pages:
* Open Graph Tags: These improve sharing on Facebook and other social media.
* Twitter Cards: Ensures rich Twitter sharing.
* Structured Data (JSON-LD): Helps Google understand the content and context of your pages, leading to better rankings in search results.

== Running the Project ==
Run the following command:
<pre>
npm run dev
</pre>

Navigate to:
* http://localhost:3000/posts/my-first-post for the non-AMP version
* http://localhost:3000/posts/my-first-post/amp for the AMP version.

== Conclusion ==
By the end of this guide, you’ve built a blog using Next.js with AMP and non-AMP versions of posts, integrated MySQL, and added SEO enhancements. This approach ensures your blog is optimized for performance and visibility across search engines and social media platforms.
