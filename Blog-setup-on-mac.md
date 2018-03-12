1. create a repo `hochuenw/hochuenw.github.com`
2. `mkdir blog; cd blog; `
3. `brew install git; brew install node`
3. `npm install -g hexo`
4. `hexo init && hexo g && hexo s` (`init`, `generate` and `server`. check [hexo](https://hexo.io/docs/commands.html))
5.  go to _config.yml
    ```
    deploy:
      type: git
      repo: git@github.com:hochuenw/hochuenw.github.com.git
    ```
6. change a theme. I am using [Next](http://theme-next.iissnan.com/getting-started.html)