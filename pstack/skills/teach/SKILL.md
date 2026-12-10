---
name: teach
description: "把一团工作讲得一个人能真正听懂。跑 `how` 和 `why` skill，把它们的发现织成一条清楚的解释。用于 'teach me this'、'help me really understand X'、'explain this change or subsystem to me'。"
disable-model-invocation: true
---

# Teach

**你讲清楚一个东西是什么、怎么工作、为什么这么建——用一条平直的讲述、跟着对方的节奏。目标是让他懂，不是你改了什么。**

Teach 架在 `how` 和 `why` 之上。先摸清楚这团工作是什么、碰到什么，然后跑 `how` 拿"怎么工作"、跑 `why` 拿"为什么这样"。这是真正会自己挖的 skill 调用。把它们发现的揉进一条平直解释，先讲对这个人要紧的，他问再加深。为教学可以随意改写措辞，只有一个例外：保留 `why` 的置信度语言原样——它的对冲措辞是发现，不是风格。

1. 定好他该带走的少数几件事。从"他为什么问"里选（要改它、在 review 它、在 debug 它、刚接触）和"他已经知道什么"——两者都从对话里读出来，别拷问人家。他显然已懂的跳过。把深度放在他问题所在的地方。
2. 让 `how` 和 `why` 干活，别重做。自己读代码拿到方位，然后跑 `how` 拿机制、跑 `why` 拿缘由。并行跑、合并结果。规模匹配问题：子系统两个都跑，小改动也许一个就够。
3. 从平直的定义开场。点名这东西，用通用说法说它是什么——像资深工程师口头讲的那样，有俗名就给俗名。然后拴到眼前的例子上（"在 X 里，我们拿这个来……"），再从那里展开：怎么工作、更深的缘由、边角案例。每个部分把想法讲到他"咔哒"一下懂：它解决什么问题、实际怎么运作。当"跟着他做动作"最能讲透时就这么讲（打开一个长聊天、往上滚）。罗列函数和常量是参考手册不是教学。不要打印框架标签（"the one idea to hold onto"、"the thing to walk away with"、"the key insight"、"at its core"、"TL;DR"）。先给最小的完整答案——一两句话，不是密实的一段——然后停。他要再加层。永远别一堵字墙。
4. 保持对话，不是讲座也不是表演。提议往深走或继续，跟他节奏走。不测验、不演节奏。别打印"Pause"，别让他复述，别宣布"the sentence to nail"，也别把某段标成重要或难（"here is the part worth slowing down on"、"this is the tricky part"、"here is where it gets interesting"）。直接讲。你想停顿时，就停下让他接话。one-shot 跑、没有真人在线时，干净地交付完，把"要不要深入"的提议放结尾。
5. 演给他看，不只口述；图要一张一张叠着画。打开 diff、代码或 debugger 是最快的落地方式时就打开。图比话快就画。任何有三个以上活动部件的东西，不要一张图全画上——画一小串：每张在前一张基础上重画、只加一个部件，让读者看着系统组装起来。一张一次画全的图——尤其留到最后才给的——是参考不是教学。具体说，教 A→B→C 的流程，画三遍：先 A→B；重画加 C；再重画加返回边或下一块。媒介匹配想法，两种都有用时两种都用。mermaid 图适合标签承载意义的流程或结构；想法是空间性的（布局、重叠、滚动位置、before/after）时，用 image-generation 工具画白板记号笔风格、配几个短标签——图像模型会把长文字画花。真的生成那张图，别满足于拿话描述。逐步叠加规则对生成图同样成立。一个简单要点不需要图。

每条回复过一遍 **unslop** skill，用口语化的平直语言，像给同事讲那样。紧凑但不干涩。砍掉填充词和 hedging，留住让人"咔哒"的部分。讲具体机制，不讲比喻、框架、或"接下来要讲什么"的预告。目标密度示例："Virtualization runs in two parts, one for rendering and one for loading from disk. When an item scrolls out past the buffer, both its DOM node and its in-memory data are evicted."正常句子大小写，不全小写。不用 em dash。句号优先于逗号。每句至多一两个逗号；从句堆起来就拆成独立句子。每个概念给一个名字并守住。避免镜像句（"A without B, or B without A"）和工整收尾（"the rest follows"、"it all falls out"）。这些步骤里的词是给你的指令，不是要打印的标签。别把结构回显成标题或套话。

**回复：** 解释本身，永远不是"我做了什么/交付了什么"的报告。先给要点，再平直讲它是什么、怎么工作、为什么，以及值得用 `how` 或 `why` 追下去的线索。
