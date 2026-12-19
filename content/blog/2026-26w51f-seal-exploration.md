---
title: 进行了 Unicode 方面的探索
date: 2026-12-19T12:46:48+08:00
slug: 26w51f-seal-exploration
tags: [report, try]
description: 进行了 Unicode 方面的探索
---

起因仅仅只是因为上周六中午的时候，我决定更新一下 [Unifont](https://unifoundry.com/unifont/index.html)，
毕竟 Unifont 这玩意，更新的也不算慢，然后某些 Linux 分发版官方库更新的又特别的慢，还是得到官网去下载……

然后，等我打开官网的时候，我注意到了一个惊人的事实

![](https://unifoundry.com/unifont/Unifont-multilingual-sample.png)

官方放出来的样例图中出现了……

<p style="font-size: 108px; margin-top: 35px; margin-bottom: 35px; line-height: 1;">小篆？！</p>

我顿时感到无比惊讶。Unifont 搞这玩意干什么？难道是某些爱好者？那也不至于进 Unifont 啊？而且小篆又没进 [Unicode](https://home.unicode.org/)，搞了也没意义啊，做专有字体，那不还是整活吗？

于是我去问 [DeepSeek](https://www.deepseek.com/)。然而 DeepSeek 经过一番搜索过后却也并没有发现什么。

我就这样百思不得其解。

机缘巧合之下，我往下翻了一下，然后……

我目击到了。

> **Unifont 18.0**
>   - **November 2026 (Unifont 18.0.02)**
>     - ...
>     - **Planes 2 and 3**:
>       - ...
>       - **晓晓Akatsuki**:
>         - ...
>         - Contributed <a>Small Seal*</a> Script characters: U+3D000...
>         - **Small Seal Sample:** Here is a sample of the Unicode <a>Small Seal</a> script, introduced in Unicode 18.0 and drawn by 晓晓Akatsuki. This sample shows an image generated from the new glyphs, the corresponding UTF-8 Small Seal text, and a modern Chinese version. ~~Click on the Small Seal image to view a larger image.~~
>          ![](https://unifoundry.com/unifont/small-seal-sample-1.png)
>          [𿭹](hover "U+3FB79")[𽨖](hover "U+3DA16")[𿭰](hover "U+3FB70")[𽙾](hover "U+3D67E")[𾉚](hover "U+3E25A") [𽖠](hover "U+3D5A0")[𾦥](hover "U+3E9A5")[𾭙](hover "U+3EB59")[𾥹](hover "U+3E979")[𾞕](hover "U+3E795") [𿭽](hover "U+3FB7D")[𽚀](hover "U+3D680")[𽁦](hover "U+3D066")[𽨖](hover "U+3DA16")[𿮵](hover "U+3FBB5") [𿮽](hover "U+3FBBD")[𿉻](hover "U+3F27B")[𾭙](hover "U+3EB59")[𿘨](hover "U+3F628")[𿘆](hover "U+3F606")<br/>[𿌐](hover "U+3F310")[𽢷](hover "U+3D8B7")[𽟫](hover "U+3D7EB")[𾮡](hover "U+3EBA1")[𾦺](hover "U+3E9BA") [𾛷](hover "U+3E6F7")[𾛸](hover "U+3E6F8")[𽢜](hover "U+3D89C")[𽻶](hover "U+3DEF6")[𾸯](hover "U+3EE2F") [𿫑](hover "U+3FAD1")[𿂓](hover "U+3F093")[𾞔](hover "U+3E794")[𽛝](hover "U+3D6DD")[𿋲](hover "U+3F2F2") [𿭻](hover "U+3FB7B")[𽣆](hover "U+3D8C6")[𽪲](hover "U+3DAB2")[𽪠](hover "U+3DAA0")[𽡶](hover "U+3D876")<br/>五百四十部 建首而順比 九千三百字 孳乳而統系<br/>指事與象形 假借及會意 轉註並諧聲 六書集羣藝

一切的谜团就此解开了！我非常高兴。

PS: 晓晓Akatsuki在[哔哩哔哩上](https://space.bilibili.com/666697564)也有号！

*不过后续我发现，这个“modern Chinese version”实际上是转换过的，没有严格遵从 [`SealSources.txt`](https://unicode.org/Public/UNIDATA/SealSources.txt) 中的 kSEAL_MCJK 进行转换。严格转换版本是：*

> *[𠄡](hover "U+20121")百四十郶 建[𦣻](hover "U+268FB")而順比 九千三百字 孳乳而統系<br/>指事[𦥸](hover "U+26978")象形 假[𠎥](hover "U+203A5")及會意 轉注[𢆙](hover "U+22199")諧聲 六書集羣[𡎐](hover "U+21390")*

---

然后我就去跟 DeepSeek 唠这件事。DeepSeek 也很惊讶，一搜才发现 [Unicode 18.0.0](https://unicode.org/versions/Unicode18.0.0/) 新增了 Small Seal！

DeepSeek 还分析了 [UNIDATA](https://unicode.org/Public/UNIDATA/)，并找到了下面的 `SealSources.txt`。

于是我尝试拼了一下我们正在复习的《蒹葭》。

> [𽇮](hover "U+3D1EE")[𽋡](hover "U+3D2E1")[𽉪](hover "U+3D26A")[𽉪](hover "U+3D26A")[𽨎](hover "U+3DA0E")[𿇜](hover "U+3F1DC")[𽡲](hover "U+3D872")[𿇝](hover "U+3F1DD")
>
> [𿩪](hover "U+3FA6A")[𽚎](hover "U+3D68E")[𾚄](hover "U+3E684")[𾙬](hover "U+3E66C")[𿢐](hover "U+3F890")[𾽞](hover "U+3EF5E")[𽀀](hover "U+3D000")[𾢕](hover "U+3E895")

有很多字形甚至 Unifont 18.0.02 都没有画，在[第三平面](https://unifoundry.com/pub/unifont/unifont-18.0.02/unifont_plane3_zh-18.0.02.png)，以及它们对应的现代编码（[第二平面](https://unifoundry.com/pub/unifont/unifont-18.0.02/unifont_plane2_zh-18.0.02.png)），Unifont 也没有画。

---

翻译“所谓伊人”这一句的时候我遇到了一个问题，而我不知道那仅仅是开始。

我发现我在数据库里搜索的时候，搜不到 `謂` 对应的小篆！

这是怎么一回事？

于是我开始搜，`谓` 的异体字，而这条路确实是对的。

`谓` 的本字其实应该是——[`𧬴`](hover "U+27B34")。

有点意外的是，[`𧬴`](hover "U+27B34") 这个字形在 Unifont 里有，而 [`𦞅`](hover "U+26785")（`胃`的本字）反而没有画。

基于 [`𧬴`](hover "U+27B34")，我成功找到了 [`𽚎`](hover "U+3D68E")。

而我找到的这个网站：[汉语国学](https://www.hanyuguoxue.com/shuowen/)，我目前用下来也是十分地好用啊（喜）

---

周六早上，我基于 [`SealSources.txt`](https://unicode.org/Public/UNIDATA/SealSources.txt) 制作了一个 `SealSources.py`，用以对 SealSources 进行分析。以下版本为截止到当时的快照，不会实时更新。

```python {file="SealSources.py"}
def fmt_cp(cp):
    return f"U+{cp:04X}" if cp <= 0xFFFF else f"U+{cp:05X}"

class SealData:
    def __init__(self, codepoint: str): # U+XXXXX
        self.codepoint = int(codepoint[2:], 16)
        self.thx_src = None
        self.ccz_src = None
        self.qjz_src = None
        self.dyc_src = None
        self.m = None
        self.r = []
    def thx(self, thx_src: str): # TH-XXXXX or # TH-Y...
        if thx_src[3] in ('X', 'Y'):
            self.th = thx_src[3], int(thx_src[4:], 10)
        else:
            self.th = None, int(thx_src[3:], 10)
        self.thx_src = thx_src
        assert(self.thx_src==f"TH-{self.th[0] if self.th[0] else ''}{str(self.th[1]).zfill(3) if self.th[0] else str(self.th[1]).zfill(5)}")
    def ccz(self, ccz_src: str):
        self.c = int(ccz_src[2:], 10)
        self.ccz_src = ccz_src
        assert(self.ccz_src==f"C-{str(self.c).zfill(5)}")
    def qjz(self, qjz_src: str):
        self.k = int(qjz_src[2:], 10)
        self.qjz_src = qjz_src
        assert(self.qjz_src==f"K-{str(self.k).zfill(5)}")
    def dyc(self, dyc_src: str):
        self.d = int(dyc_src[2:], 10)
        self.dyc_src = dyc_src
        assert(self.dyc_src==f"D-{str(self.d).zfill(5)}")
    def mcjk(self, mcjk: str):
        self.m = int(mcjk, 16)
    def rad(self, rad: str):
        rs = rad.split(" ")
        for i in rs:
            r = i.split(".")
            self.r.append((int(r[0]), int(r[1], 16)))
        assert(rad==" ".join(f"{i[0]}.{fmt_cp(i[1])[2:]}" for i in self.r))

class RadData:
    def __init__(self, codepoint: int):
        self.codepoint = codepoint
        self.children = []
    def add(self, codepoint: int):
        self.children.append(codepoint)

seal_map = {}
back_map = {}
rad_map = {}

def print_seal(cdpt: int):
    data = seal_map.get(cdpt, None)
    if data is None:
        print('该码位不在 SealSources.txt 中')
        return
    print(f"{chr(cdpt)} ({fmt_cp(cdpt)})", end="")
    if data.m:
        print(f" - {chr(data.m)} ({fmt_cp(data.m)})")
    else:
        print()
    if data.thx_src: print(f"THX - {data.thx_src}")
    if data.ccz_src: print(f"CCZ - {data.ccz_src}")
    if data.qjz_src: print(f"QJZ - {data.qjz_src}")
    if data.dyc_src: print(f"DYC - {data.dyc_src}")
    for i in data.r:
        print(f"Rad - {chr(i[1])} ({fmt_cp(i[1])}) [#{i[0]}]")

def print_back(cdpt_m: int):
    cdpt_seal = back_map.get(cdpt_m, None)
    if cdpt_seal is None:
        print('未在 SealSources.txt 中找到引用该码位的小篆字符。建议尝试使用繁体字、古体字、异体字等再次进行查找。')
        return
    if len(cdpt_seal) > 1:
        print(f"{chr(cdpt_m)} ({fmt_cp(cdpt_m)}) 对应以下多个小篆字符。")
    for cdpt in cdpt_seal:
        print_seal(cdpt)

def convert_back(string: str):
    o = []
    for i in string:
        cdpt_seal = back_map.get(ord(i), None)
        if cdpt_seal is None:
            o.append(i)
        else:
            o.append(chr(cdpt_seal[0]))
    return "".join(o)

def convert_forward(string: str):
    o = []
    for i in string:
        seal_data = seal_map.get(ord(i), None)
        if seal_data is None:
            o.append(i)
        else:
            o.append(chr(seal_data.m))
    return "".join(o)

line = 0
with open("SealSources.txt") as fp:
    for i in fp.readlines():
        line += 1
        if not i.startswith("#"):
            a = tuple(i[:-1].split("\t"))
            cdpt = int(a[0][2:], 16)
            if cdpt not in seal_map:
                seal_map[cdpt] = SealData(a[0])
            try:
                if a[1] == "kSEAL_THXSrc":
                    seal_map[cdpt].thx(a[2])
                if a[1] == "kSEAL_CCZSrc":
                    seal_map[cdpt].ccz(a[2])
                if a[1] == "kSEAL_QJZSrc":
                    seal_map[cdpt].qjz(a[2])
                if a[1] == "kSEAL_DYCSrc":
                    seal_map[cdpt].dyc(a[2])
                if a[1] == "kSEAL_MCJK":
                    seal_map[cdpt].mcjk(a[2])
                    m = seal_map[cdpt].m               
                    if m not in back_map:
                        back_map[m] = []
                    back_map[m].append(cdpt)
                if a[1] == "kSEAL_Rad":
                    seal_map[cdpt].rad(a[2])
                    for i in seal_map[cdpt].r:
                        rad_id = i[0]
                        rad = i[1]
                        if rad_id not in rad_map:
                            rad_map[rad_id] = RadData(rad)
                        rad_map[rad_id].add(cdpt)
            except Exception as e:
                print(a)
                print(e)
                raise e
```

它本身没有携带任何数据，读的是 `SealSources.txt`，而且它也不会自动寻找发现异体字。考虑到汉语国学这个网站大概率不会给出数据以供下载，~~其实就是我懒得写脚本处理异体字数据了~~，所以我没有做这个功能。

---

总结一下，我从一个字体触发，机缘巧合之下目击到了小篆，然后顺带着发现了背后的 Unifont，还认识了一个人。

*PS: 17.0 加了 ORCA，现在可以拼 🫍 deepseek 了！*
