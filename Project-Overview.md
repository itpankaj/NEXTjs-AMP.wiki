= Next.js Blog with AMP and Non-AMP Pages, MySQL Integration, and SEO Optimization =

This guide covers how to create a blog using Next.js that supports AMP and non-AMP versions of each post, integrates with a MySQL database, and includes SEO features such as Open Graph, Twitter Cards, and structured data for search engines.

== Table of Contents ==
# [[Project Overview]]
# [[Prerequisites]]
# [[Project Setup]]
# [[Folder Structure]]
# [[MySQL Database Setup]]
# [[Database Connection Helper]]
# [[Reusable Components]]
# [[Non-AMP Page]]
# [[AMP Page]]
# [[SEO Enhancements]]
# [[Running the Project]]
# [[Conclusion]]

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
