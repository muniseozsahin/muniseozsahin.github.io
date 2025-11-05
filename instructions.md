# 🌍 How to Publish a Website on GitHub Pages

Follow these steps to make your HTML, CSS, and JavaScript website live on the internet for free using **GitHub Pages**.

---

## 🧰 What You Need
- In the terminal paste the install Homebrew link which is found in their homepage 
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- A free [GitHub account](https://github.com)
- Git installed on your computer → [Download Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/download) for editing and Git integration
- Your project files (`index.html`, `styles.css`, `script.js`, etc.)

---

## 🏗️ Step 1. Create a Repository

### Option A — Personal Site (recommended for practice)
Create a special repository **named exactly like this**: 

- `YOUR_USERNAME`.github.io

Replace `YOUR_USERNAME` with your actual GitHub username  
Example: if your GitHub username is `emineoz`, name the repo:`emineoz.github.io`

GitHub Pages automatically publishes from this special repo.

### Option B — Project Site
If this is for a single project, create a repo named something like: `fun-tests-website`


Both types work; the only difference is the URL:
- Personal site → `https://YOUR_USERNAME.github.io/`
- Project site → `https://YOUR_USERNAME.github.io/fun-tests-website/`

---

## 💻 Step 2. Push Your Files to GitHub

Open your terminal or VS Code terminal inside your project folder:

### Step 1. If this is your first time to push github: 
1. Configure your name and email (shown in commits):

```bash
git config --global user.name "muniseozsahin"
git config --global user.email "muniseozsahin@gmailg.com"
```

2. Log in to GitHub using HTTPS or SSH:

HTTPS → You’ll be prompted for your GitHub username and a Personal Access Token
(Create one at: github.com/settings/tokens)

SSH → Add an SSH key (advanced, but easier long-term)

generate ssh key
```bash
ssh-keygen -t ed25519 -C "muniseozsahin@gmail.com" -f ~/.ssh/id_ed25519_github
```
This will create:
```sh
~/.ssh/id_ed25519_github        ← private key
~/.ssh/id_ed25519_github.pub    ← public key
```

add the key to SSH agent
```sh
ssh-add ~/.ssh/id_ed25519_github
```

Add this configuration to your ~/.ssh/config file (so Git knows to use that key for GitHub):
```sh
nano ~/.ssh/config 
touch ~/.ssh/config 
code ~/.ssh/config 

# copy and paste the following to ~/.ssh/config and control+x press Y to save
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_github
  AddKeysToAgent yes
```

Copy and add the public key to GitHub:
```sh
cat ~/.ssh/id_ed25519_github.pub
```
Then paste it in
→ GitHub → Settings → SSH and GPG keys → New SSH key.

### Step 2. If you have already setup the credentials and already pushed to github successfully

```bash
# 1. Initialize Git (creates a local repository)
git init

# 2. Add all files
git add .

# 3. Commit your first version
git commit -m "Initial commit: website files"

# 4. Rename main branch (GitHub uses 'main')
git branch -M main

# 5. Link your local folder to the GitHub repository
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 6. Push the files to GitHub
git push -u origin main

```


## 🌍 Step 3. Enable GitHub Pages
In your repository on GitHub, click the ⚙️ Settings tab.

On the left sidebar, select Pages.

Under Source, choose:

Option 1: If you are using Repository name: YOUR_USERNAME.github.io
- Deploy from a branch
- Branch: main
- Folder: / (root)
- Click Save ✅


GitHub will show your published site URL: `https://YOUR_USERNAME.github.io/`

or, for project repos:

`https://YOUR_USERNAME.github.io/your-repo-name/`

* [read more about this](#more-about-github-pages)


## ⏳ Step 4. Wait and Check
Wait about 1–2 minutes.

Refresh the Settings → Pages tab.

When you see a green success message, click the link to visit your live site 🎉


## 🧠 Step 5. Update Your Site
Whenever you change files:

```bash
git add .
git commit -m "Updated site content"
git push
```

GitHub Pages will automatically refresh your site within about a minute.





----
# More About GitHub Pages 
## Understanding the purpose of the main site and lists sub-projects neatly

# 🌍 Welcome to My GitHub Pages Hub

This repository (`YOUR_USERNAME.github.io`) hosts my **main GitHub Pages website** — a central place where you can explore all my mini-projects and fun web experiments.

Every project listed below lives in its own GitHub repository and is published automatically through **GitHub Pages**.

---

## 🧭 About This Site

- This repository itself can include a home page (`index.html`) listing links to other sites.
- Each project has its own repository, for example:
  - `fun-tests-website`
  - `taylor-swift-mood`
  - `bluh-bluh-website`
- GitHub automatically serves each of them at: `https://YOUR_USERNAME.github.io/<repository-name>/`


If you open **https://YOUR_USERNAME.github.io/**, you’ll see this homepage — a simple index linking to all my projects.

---

If you open **https://YOUR_USERNAME.github.io/**, you’ll see this homepage — a simple index linking to all my projects.

---

## 💫 My Published Projects

| Project | Description | Live Link |
|----------|--------------|-----------|
| 🎵 **Taylor Swift Mood Recommender** | Pick a mood and get a song suggestion. | [View Project](https://YOUR_USERNAME.github.io/taylor-swift-mood/) |
| ✨ **Fun Tests Website** | Collection of small personality or trivia quizzes. | [View Project](https://YOUR_USERNAME.github.io/fun-tests-website/) |
| 🌸 **Bluh Bluh Website** | A creative practice page for HTML/CSS experiments. | [View Project](https://YOUR_USERNAME.github.io/bluh-bluh-website/) |

*(Add more rows as new projects are published.)*

---

## ⚙️ How It Works

- GitHub Pages automatically builds and hosts static websites from repositories.
- Only **one** personal site (`YOUR_USERNAME.github.io`) can exist per account.
- You can have **unlimited project sites**, each one hosted under its own sub-path.

---

## 🧩 Folder Layout (for this repo)

YOUR_USERNAME.github.io/

├─ index.html ← Home page listing links to your projects

├─ styles.css ← Shared style sheet (optional)

└─ README.md ← This file


