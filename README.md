<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FAMBER - Connect. Share. Enjoy.</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f0f5ff;
      color: #14264b;
    }
    header {
      background: #075bea;
      color: white;
      padding: 22px;
      text-align: center;
    }
    header h1 { margin: 0; font-size: 34px; }
    .container {
      max-width: 700px;
      margin: 35px auto;
      padding: 20px;
    }
    .card {
      background: white;
      padding: 25px;
      border-radius: 16px;
      box-shadow: 0 4px 18px #00000012;
      margin-bottom: 20px;
    }
    button {
      background: #075bea;
      color: white;
      border: 0;
      padding: 12px 22px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
    }
    input {
      padding: 12px;
      width: 100%;
      margin: 10px 0;
      border: 1px solid #ccc;
      border-radius: 8px;
    }
    footer { text-align: center; padding: 20px; }
  </style>
</head>
<body>
  <header>
    <h1>FAMBER</h1>
    <p>Connect. Share. Enjoy.</p>
  </header>

  <main class="container">
    <section class="card">
      <h2>Welcome to FAMBER!</h2>
      <p>Connect with friends, share photos and videos, chat and enjoy together.</p>
      <button onclick="alert('Welcome to FAMBER!')">Get Started</button>
    </section>

    <section class="card">
      <h2>Create a Post</h2>
      <input id="postText" placeholder="What's on your mind?">
      <button onclick="createPost()">Share Post</button>
    </section>

    <section id="posts"></section>
  </main>

  <footer>© 2026 FAMBER. Connect. Share. Enjoy.</footer>

  <script>
    function createPost() {
      const input = document.getElementById('postText');
      const message = input.value.trim();
      if (!message) {
        alert('Please write something first!');
        return;
      }
      const post = document.createElement('div');
      post.className = 'card';
      post.textContent = message;
      document.getElementById('posts').prepend(post);
      input.value = '';
    }
  </script>
</body>
</html>



Important: This is only a basic starting website. Login, real accounts, messaging and video calls are not connected yet.

Tell me when you have pasted the code.

















BUT GIVE ME LINK WHERE I HAVE TO PAST CODE












Click this direct link:
OPEN YOUR GITHUB REPOSITORY

Then:
1. Open your famber-website repository.
2. Click Add file.
3. Click Create new file.
4. In the filename box, type index.html.
5. Paste the code I gave you into the big white box.
6. Click Commit changes.
Important: If you send me a screenshot of your GitHub page, I can point to exactly where you need to click.
