---

# 登陆与注销

## API/checkAuth.php

检查用户授权情况。若用户授权则返回用户信息

```JSON
{
    "result": "succeed",
    "userID": "",
    "userName": "",
    "userPic": "",
    "isAdmin": false
}
```

否则返回forbidden

```JSON
{
    "result": "forbidden"
}
```

## API/authorize.php

跳转到这个页面可以进行登陆授权操作。外部访问会跳转到易班应用回调地址获取参数。易班的应用地址应当设置到该页面上。在获取授权后会跳转到index.html。

## API/revoke.php

跳转到这个页面可以进行退出操作。在操作成功后会跳转到提示页面。

## API/login.php

还书用户登录专用接口。仅限https协议。以POST方式发送以下数据：

```JavaScript
{
    "userName": "userName",
    "pwd": "password"
]
```

返回以下内容：

```JSON
{
    "result": "succeed, forbidden"
}
```

---

# 书籍信息录入

## 信息录入助手 API/helper.php

这个页面通过ISBN号，查询豆瓣API，获取部分图书信息。

GET方式请求（按照jQuery中ajax的参数用法）

```JavaScript
{
    isbn13: "9787302308812"
}
```

JSON返回

```JSON
{
    "subtitle": "",
    "author": [
        "李东博"
    ],
    "pubdate": "2013-6-1",
    "tags":[
        {"count":27,"name":"数学","title":"数学"},
        {"count":21,"name":"数学建模","title":"数学建模"},
        {"count":14,"name":"数学模型","title":"数学模型"},
        {"count":3,"name":"模型","title":"模型"},
        {"count":2,"name":"我的大学教材","title":"我的大学教材"},
        {"count":2,"name":"教材","title":"教材"},
        {"count":2,"name":"教材，数学","title":"教材，数学"},
        {"count":2,"name":"专业","title":"专业"}
    ],
    "origin_title": "",
    "pages": "548",
    "images": {
        "small": "https://img1.doubanio.com\/spic\/s28374198.jpg",
        "large": "https://img1.doubanio.com\/lpic\/s28374198.jpg",
        "medium": "https://img1.doubanio.com\/mpic\/s28374198.jpg"
    },
    "alt": "https:\/\/book.douban.com\/subject\/24708139\/",
    "publisher": "清华大学出版社",
    "isbn13": "9787302308812",
    "title": "HTML5+CSS3从入门到精通",
    "alt_title": "",
    "summary": "《HTML5+CSS3从入门到精通》（清华社“视频大讲堂”大系）通过基础知识+中小实例+综合案例的方式，\n讲述了用HTML5+ CSS3设计构建网站的必备知识，相对于权威指南、高级程序设计、开发指南同类图书，本书是一本适合快速入手的自学教程。内容有：创建HTML5文档，实战HTML5表单，实战HTML5绘画，HTML5音频与视频，Web存储，离线应用，Workers多线程处理，Geolocation地理位置等技术。CSS3部分主要介绍了CSS3概述，CSS选择器，文本、字体与颜色，背景和边框，2D变形，设计动画，网页布局、用户界面以及CSS3的其他新特性。\n《HTML5+CSS3从入门到精通》内容涵盖了HTML5+CSS3的所有重要特性，通过大量实际案例对HTML5+CSS3的重要特性进行了详细讲解，内容全面丰富，易于理解，能够帮助读者提升实际应用技能。\n本书内容翔实、结构清晰、循序渐进，基础知识与案例实战紧密结合，既可作为HTML5+CSS3初学者的入门教材，也适合作为中高级用户对新技术作进一步学习的参考用书。本书显著特色有：\n1．同步视频讲解，让学习更为直观高效。227节大型高清同步视频讲解，先看视频再学习效率更高。\n2．海量精彩实例，用实例学更轻松快捷。225个精彩实例，模仿练习是最快捷的学习方式。\n3．精选实战案例，为高薪就业牵线搭桥。31个实战案例展示可为以后就业积累经验。\n4．完整学习套餐，为读者提供贴心服务。参考手册11部、网页模版83类、素材源程序，让学习更加方便。\n5．讲解通俗翔实，看得懂学得会才是硬道理。",
    "price": "CNY 69.80"
}
```

## 书籍信息录入 API/newbook.php

以POST方式上传数据

```JavaScript
{
    amount: 1,
    location: "2号书架4层5格",
    subtitle: "",
    author: [
        "李东博"
    ],
    pubdate: "2013-6-1",
    tags: [
        "HTML5",
        "CSS3",
        "HTML5+CSS3从入门到精通",
        "Web开发",
        "技术",
        "计算机",
        "前端",
        "编程"
    ],
    origin_title: "",
    pages: 548,
    images: {
        small: "https://img1.doubanio.com\/spic\/s28374198.jpg",
        large: "https://img1.doubanio.com\/lpic\/s28374198.jpg",
        medium: "https://img1.doubanio.com\/mpic\/s28374198.jpg"
    },
    alt: "https:\/\/book.douban.com\/subject\/24708139\/",
    publisher: "清华大学出版社",
    isbn13: "9787302308812",
    title: "HTML5+CSS3从入门到精通",
    alt_title: "",
    summary: "《HTML5+CSS3从入门到精通》（清华社“视频大讲堂”大系）通过基础知识+中小实例+综合案例的方式，\n讲述了用HTML5+ CSS3设计构建网站的必备知识，相对于权威指南、高级程序设计、开发指南同类图书，本书是一本适合快速入手的自学教程。内容有：创建HTML5文档，实战HTML5表单，实战HTML5绘画，HTML5音频与视频，Web存储，离线应用，Workers多线程处理，Geolocation地理位置等技术。CSS3部分主要介绍了CSS3概述，CSS选择器，文本、字体与颜色，背景和边框，2D变形，设计动画，网页布局、用户界面以及CSS3的其他新特性。\n《HTML5+CSS3从入门到精通》内容涵盖了HTML5+CSS3的所有重要特性，通过大量实际案例对HTML5+CSS3的重要特性进行了详细讲解，内容全面丰富，易于理解，能够帮助读者提升实际应用技能。\n本书内容翔实、结构清晰、循序渐进，基础知识与案例实战紧密结合，既可作为HTML5+CSS3初学者的入门教材，也适合作为中高级用户对新技术作进一步学习的参考用书。本书显著特色有：\n1．同步视频讲解，让学习更为直观高效。227节大型高清同步视频讲解，先看视频再学习效率更高。\n2．海量精彩实例，用实例学更轻松快捷。225个精彩实例，模仿练习是最快捷的学习方式。\n3．精选实战案例，为高薪就业牵线搭桥。31个实战案例展示可为以后就业积累经验。\n4．完整学习套餐，为读者提供贴心服务。参考手册11部、网页模版83类、素材源程序，让学习更加方便。\n5．讲解通俗翔实，看得懂学得会才是硬道理。",
    price: "69.80"
}
```

成功返回

```JSON
{
    "result": "succeed"
}
```

权限不够返回

```JSON
{
    "result": "forbidden"
}
```

失败返回

```JSON
{
    "result": "fail"
}
```

## 编辑书籍信息 API/edit.php

以GET方式请求则返回书籍的所有信息，与newbook.php上传的数据一致。以POST方式发送书籍ISBN和要修改的域和内容则更新数据。返回操作状态（成功，失败，禁止）。

```JSON
{
    "isbn13": "9787302308812",
    "title": "HTML5-CSS3"
}
```

---

# 书籍查询

## API/isbn.php

返回指定ISBN的书籍的信息。包含位置和数量。GET发送isbn号。

```JavaScript
{
    isbn: "9787111111111"
}
```

返回：

```JSON
{
    "result": "succeed",
    "books": [
        {
            "amount": 1,
            "location": "2号书架4层5格",
            "subtitle": "",
            "author": [
                "李东博"
            ],
            "pubdate": "2013-6-1",
            "tags": [
                "HTML5",
                "CSS3",
                "HTML5+CSS3从入门到精通",
                "Web开发",
                "技术",
                "计算机",
                "前端",
                "编程"
            ],
            "origin_title": "",
            "pages": "548",
            "images": {
                "small": "https://img1.doubanio.com\/spic\/s28374198.jpg",
                "large": "https://img1.doubanio.com\/lpic\/s28374198.jpg",
                "medium": "https://img1.doubanio.com\/mpic\/s28374198.jpg"
            },
            "alt": "https:\/\/book.douban.com\/subject\/24708139\/",
            "publisher": "清华大学出版社",
            "isbn13": "9787302308812",
            "title": "HTML5+CSS3从入门到精通",
            "alt_title": "",
            "summary": "《HTML5+CSS3从入门到精通》（清华社“视频大讲堂”大系）通过基础知识+中小实例+综合案例的方式，\n讲述了用HTML5+ CSS3设计构建网站的必备知识，相对于权威指南、高级程序设计、开发指南同类图书，本书是一本适合快速入手的自学教程。内容有：创建HTML5文档，实战HTML5表单，实战HTML5绘画，HTML5音频与视频，Web存储，离线应用，Workers多线程处理，Geolocation地理位置等技术。CSS3部分主要介绍了CSS3概述，CSS选择器，文本、字体与颜色，背景和边框，2D变形，设计动画，网页布局、用户界面以及CSS3的其他新特性。\n《HTML5+CSS3从入门到精通》内容涵盖了HTML5+CSS3的所有重要特性，通过大量实际案例对HTML5+CSS3的重要特性进行了详细讲解，内容全面丰富，易于理解，能够帮助读者提升实际应用技能。\n本书内容翔实、结构清晰、循序渐进，基础知识与案例实战紧密结合，既可作为HTML5+CSS3初学者的入门教材，也适合作为中高级用户对新技术作进一步学习的参考用书。本书显著特色有：\n1．同步视频讲解，让学习更为直观高效。227节大型高清同步视频讲解，先看视频再学习效率更高。\n2．海量精彩实例，用实例学更轻松快捷。225个精彩实例，模仿练习是最快捷的学习方式。\n3．精选实战案例，为高薪就业牵线搭桥。31个实战案例展示可为以后就业积累经验。\n4．完整学习套餐，为读者提供贴心服务。参考手册11部、网页模版83类、素材源程序，让学习更加方便。\n5．讲解通俗翔实，看得懂学得会才是硬道理。",
            "price": "CNY 69.80"
        }
    ]
}
```