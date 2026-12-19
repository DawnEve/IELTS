英语读报，保鲜英文，备考英语！
英语读报，为掌握英语提供工具和方法。


英语水平提高的秘诀：精听，转述，影读，仿写。

- 单词是基石
- 重复是捷径

- 听读先行
- 输出（说和写）倒逼输入



====================================
访问方法:
url: ielts.biomooc.com
local: ielts.dawneve.cc

1.网页
# 新文字模板 with 顶部目录 & 右下角目录: listening/words_HarryPotter4.html
# 外联添加 class="external_link"




==================================== 单词基石
背单词：英语国家13岁就达到2万单词了。
/word/index.html


1.本地基于文件的背单词工具 /wordKing/


2.查单词的js工具工具 dawnDict.js: web划词搜索，使用bing词典
reading/dawnReader.html F12
划词搜索, F12 console>>
var s=document.createElement("script");s.src="https://ielts.dawneve.cc/wordKing/dawnDict.js";document.body.append(s);
注：大概率本地不支持https，需要修改为http

3.基于mysql的背单词工具 
(1)远端开 docker 版的 mysql 服务, 端口 7070(Y) / 8070(J1):
(2)本地win10 开20180 端口服务: PS G:\xampp\htdocs\IELTS\dict> python index.py

	背单词 /dict/scanWord.html?page=20&aim=5 共7个aim可供选择
	查单词 /dict/index.html?word=dwell
	语料库 /dict/sentence.html?id=433&word=dwell
	#
	写易错单词 /dict/recite.html

(3)[季度备份] 快速备份词典sql语句的方法，主要是词典单个文件。
	navicat 点开数据库-表；菜单 文件-导出向导；是，表类型 选sql；
	下一步 选择 word_ms表，第二列 导出到 \dict\backup\tb_20250927-word_ms.sql;
	下一步 默认全部栏位
	然后sql文件保存到: 硬盘，QQ群，网盘等

	数据库 how to 季度备份? dict/ReadMe.txt 6

#
单词发音 (英语单词复(ting)读(xie)机 https://github.com/onebigear/IELTS-Repeater/)
http://dict.youdao.com/dictvoice?type=1&audio=repeat
http://dict.youdao.com/dictvoice?type=2&audio=repeat




==================================== 读
英语读报: 读一米才可能流畅起来。

1. 报纸

/en/links.html 
英语本土期刊链接列表

/reading/ 阅读器，选词翻译。保存为纯文本，支持html标签和简单的格式化class样式: .light,.grey,
会员 only.

/en/wechat.html 报纸摘要

/reading/wechat/ 微信公众号 模板/草稿
/reading/wechat/Eng_tpl-HP4-v5.html?text=20250930&num=91 公众号模板系统v5: md to html



2. 小说
哈利波特
怦然心动

隐身人
时间机器

动物农场
美丽新世界

傲慢与偏见
指环王




==================================== 听
听力王
/listening/ABplayer.html
- 听力王播放器，支持AB复读，专业听写工具
- 听力mp3材料放到webPan项目中，可生成外链： https://github.com/DawnEve/webPan.py


/listening/VideoABplayer.html
- 听力王-视频版



==================================== 说
录音展示
网易云音乐 https://music.163.com/#/djradio?id=334046051

网盘： https://pan.baidu.com/s/1qXHOpHi?pwd=x7ur



==================================== 写
仿写句子
/writing/

自由仿写: 每个话题仿写30个句子，用到各个角度、各种句型。




==================================== 语法
5个基本句型
时态、语态
3大类共14从句



==================================== 少儿英语

AI 编写的牛津树学习web界面: code/webPlayer4OxfordReadingTree/

