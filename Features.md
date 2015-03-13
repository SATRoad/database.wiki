This is a wiki page for website features.

### Features

1. A Practice Bank with Detailed Explanations
2. Great Formula Support, based on Mathjax (maybe)
2. Questions and be sorted and selected based on topics.
3. Questions can also be sorted and selected based on difficulty levels.
3. 记录孩子们在每道题上的表现
4. 错题集的自动整理
5. 题目中的词汇的自动识别，然后可以变成一些扩展
6. 学生上传题目，允许学生将其加入自己的错题库。同时这些题目也可以作为新的习题扩充（学生输入时是否可以有检测功能，检查这道题是否已经在题库中？这必然是个远期功能，还需要进行公式输入上的教学辅导）。
7. 习题的分发，录入机制

后台
1. 题目存储在MySQL或者其他的SQL里面（NoSQL?）
2. 每道题目都有自己的独立编号（不是数据库ID，而是一个便于记忆编号，是直接显示给用户的比如Ch2-115之类的），用于给孩子们排查错误。
3. 题目的种类，章节都需要有分类，能够定位出题目所属的章节，所属的知识点（一道题如果属于多个知识点，也需要全部被包含——数据库里面应该有类似的类型能够存储同一属性下的多个值）
4. 为了防止前期的盗链，有可能一开始需要将题目转成图片的形式，并打好水印。

前台
