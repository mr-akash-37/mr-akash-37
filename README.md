## Hi there 👋


mkdir mr-akash-37 && cd mr-akash-37
git init -b main
printf "%s" "<PASTE THE README CONTENT HERE>" > README.md
git add README.md && git commit -m "feat: add profile README"
gh repo create mr-akash-37 --public --source=. --remote=origin --push
``
