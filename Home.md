

## 先来尝个鲜


> 此例用于尝鲜。
>
> __作用: 爬取教学文件系统的课程表和调补课界面。__


运行下述脚本就能在 __`运行目录/test_data/`__ 文件夹下，获得教务系统中的`课表页(csch.html)`和`调补课页(adj.html)`。


```python
#!/usr/bin/python

import life_in_tkk

# 爬得文件的存储位置 -- (默认为 $脚本运行目录$ 下)
life_in_tkk.tkktools.csch_addr = './test_data/csch.html'
life_in_tkk.tkktools.cadj_addr = './test_data/adj.html'
life_in_tkk.tkktools.pic_addr = './test_data/verify.png'

# user: 教务系统的用户名 | passwd: 登陆教务系统的密码
user = "your student ID"
passwd = "the passwd matched your student ID"

jw_html = life_in_tkk.Tkk_html()
#爬取网页
jw_html.login2jw(user,passwd)
```
