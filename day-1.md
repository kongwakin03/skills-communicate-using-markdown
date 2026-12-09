# Daily Learning

A daily practice log: make one small change, check its result, and leave a clear record.

## Morning Planning

<img alt="Cloudy morning" src="https://octodex.github.com/images/cloud.jpg" width="100" align="right">

- [ ] Check out the [github blog](https://github.blog/) for topic ideas.
- [ ] Learn about [GitHub Pages](https://skills.github.com/#first-day-on-github).
- [ ] Convert my first blog post into an actual webpage.

## Review

今天练习把一条命令整理成可阅读的笔记：先辨认输入、输出文件，再查看过滤器参数。下面使用 [ffmpeg](https://www.ffmpeg.org) 演示画面的反色、色相和对比度调整。

```bash
ffmpeg -i input.mp4 -vf "negate,hue=h=180,eq=contrast=1.2:saturation=1.1" output.mp4
```

代码块保留了命令原本的符号；语言标记 `bash` 则帮助预览页面显示语法高亮。
