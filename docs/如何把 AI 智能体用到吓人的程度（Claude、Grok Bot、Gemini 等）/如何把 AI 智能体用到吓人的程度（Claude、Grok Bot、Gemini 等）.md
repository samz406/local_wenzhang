作者：Greg Isenberg

原文：https://x.com/gregisenberg/status/2128546860163879229

翻译 Url：https://github.com/samz406/local_wenzhang/blob/main/docs/%E5%A6%82%E4%BD%95%E6%8A%8A%20AI%20%E6%99%BA%E8%83%BD%E4%BD%93%E7%94%A8%E5%88%B0%E5%90%93%E4%BA%BA%E7%9A%84%E7%A8%8B%E5%BA%A6%EF%BC%88Claude%E3%80%81Grok%20Bot%E3%80%81Gemini%20%E7%AD%89%EF%BC%89/%E5%A6%82%E4%BD%95%E6%8A%8A%20AI%20%E6%99%BA%E8%83%BD%E4%BD%93%E7%94%A8%E5%88%B0%E5%90%93%E4%BA%BA%E7%9A%84%E7%A8%8B%E5%BA%A6%EF%BC%88Claude%E3%80%81Grok%20Bot%E3%80%81Gemini%20%E7%AD%89%EF%BC%89.md

# 如何把 AI 智能体用到吓人的程度（Claude、Grok Bot、Gemini 等）

![封面](images/01_cover.jpg)

这差不多就是用 AI 智能体、并把它们的潜力多挤出来一点的默认指南。眼下你要是在创业、想找工作，或想加薪，这大概是最该学的一项本事。

要是你能把这篇文章看到最后，你用 AI 的水平，大概就能超过 99.9% 的人。

大多数人每天都在用 AI，却只用到了它能力的一小部分。打开一个对话窗口，打个问题，拿到一个还行的回答，然后就走了。

真正建立起优势的人，用的是同一批模型，但他们有一套围着模型转的配置：怎么给它写任务简报，一份它能读的记忆，给反复要做的工作写好的说明，以及一套检验这一切是否真的在起作用的办法。

我觉得奇怪的是，这类事几乎没人讲清楚。你总会听到：该建一套记忆系统，该自己写技能，该跑评估（evals），然后就没人教你到底怎么做！！

所以我写了这份指南——如果我自己从零开始，就会想要的那种。一共七个部分，每一部分都配了可以直接复制的提示词和文件。

![图 1：真正拉开差距的，是模型周围那套配置](images/02_fig1_overview.jpg)

每个人起步时，中间用的都是同一个模型。它下面的五个框，就是这份指南的前五个部分；最后两部分，讲的是怎么把这套东西跑得更大。

## 先选好智能体住在哪儿

智能体工具分两种（这份指南两种都适用）。

第一种跑在你自己的电脑上，依托的是一个装满文件的文件夹。Claude Code 和 Codex 是这种，你自己托管的开源方案也是，比如 Hermes Agent 和 OpenClaw。每个文件你都看得到，可以全部放进 git，也可以让不同的模型指向同一个文件夹。这份指南里的例子，大多是按这种来写的。

第二种跑在云端，笔记本盖上了它也还在转。眼下大家聊得最多的是 Grok Bot（也是我个人最爱！！）。你给每个 bot 一个角色，它自己记自己的记忆；它们在云端的电脑上干活，你还可以把好几个放进同一个群聊，让它们互相交接任务。

要是走 Grok Bot 这条路，指南里的各个部分可以很干净地对应过去。我写在 AGENTS.md 里的规则，放到 bot 的描述里就行。记忆文件夹变成 bot 自己的记忆。有一点值得知道：每个 bot 的记忆是分开的，技能却是你所有 bot 共用的。所以关于你和业务的事实，要么告诉每个用得着的 bot，要么放进一个它们都能读的共享文件。日程在这儿叫 routine（例行任务）。第六部分的并行做法，则变成一个群聊：一个 bot 负责分发任务，另一个 bot 的唯一工作就是检查。

这件事我不会纠结太久。我会选那个你每天都会打开的；如果你不太懂技术，云端 bot 起步更轻松。不管选哪个，我还是会把记忆、技能和 evals 另存一份纯文本文件，这样以后有更好的工具，你随时能搬走。

## 1. 像带新人一样写任务简报

所谓会写提示词，大多其实是会写一份好的任务简报。有人只打了一行字，得到一个平庸的回答，通常就会怪模型；可模型手里本来也就只有那一行。

想想看，你把一个项目交给一个聪明的人，而那是他第一天上班，你会怎么交代。你会告诉他你要什么、为什么重要，做完是什么样子，以及哪些事情别碰。智能体需要的是一样的东西，而且最好每次都用同一种写法记下来。

> Goal: [what I want, and why it matters]
> Context: [who this is for, what already exists, files to read first]
> Done looks like: [the exact output, the format, the length]
> Avoid: [mistakes I've seen before, things I don't want]
> Check your work: [how to test it before you show me]
>
> Before you start, ask me up to five questions about anything unclear.

简报的最后一行，比前面所有内容都更管用。智能体开工前先问你问题，就能趁这些窟窿还便宜好补的时候，把它们找出来。

下面是这份模板填好以后、用在一个真实任务上的样子。

> Goal: Write the November investor update. Two investors are deciding on the bridge round this month, so it needs to be clear and accurate.
> Context: Read brain/projects/fundraise.md and the last three updates in updates/. The numbers are in metrics/november.csv.
> Done looks like: One email under 300 words. Numbers first, then two wins, one problem and one ask.
> Avoid: Adjectives about growth. Any number that isn't in the CSV. The "exciting month" opening I rejected last time.
> Check your work: Every number matches the CSV. Then read it once as a skeptical investor and tell me what they'd push back on.
>
> Before you start, ask me up to five questions about anything unclear.

事情要是比较大，我还会先让它出一份计划，我点头了再动手。而且你要是在意风格，就给它看一个你喜欢的例子，再给一个你受不了的——例子教得比形容词快。

要是拿不准这份简报够不够清楚，就想象把它交给一个聪明的实习生，而他手头再没有别的背景。如果他单靠那一页就能把活干完，智能体同样可以。

等这套模板用顺手了，我还会再加几手。

简报我会口述，而不是打字。大多数人打字就写一行，开口却能讲两分钟，而这两分钟里，正好装着智能体缺的那些背景。简报可以又乱又散，因为你可以让智能体把你说的话整理进模板，再交回给你看。

Avoid 栏里最有用的，是你已经试过、但没成的那些事。这样智能体就不会把你上周刚否掉的点子，原封不动再递给你一遍。

智能体默认也会顺着你说，所以我会特意要求它提出不同意见。它把计划拿出来之后，问它：如果这是它自己的项目，会怎么换一种做法，以及你漏掉了什么。这个回答，常常比计划本身更好。

结果不理想时，人很容易上手改一改产出，然后接着往下走。我会回头去改简报，再跑一遍。多花几分钟，而改好的简报下次要用时还在。

我还会把每份简报都存进一个文件夹。那些你会反复拿出来用的，其实是在告诉你该写哪些技能。这个我们第三部分再讲。

## 2. 给它一份记忆

没有记忆，每次会话都从零开始，你一天里会有惊人的一部分时间，花在把自己重新解释一遍上。记忆系统听起来很复杂，其实就是一个装着纯文本文件的文件夹，你的智能体在动手之前会先读它。

你可以先从少数几个文件起步。

> brain/
>   AGENTS.md: the rules (read these files first, never overwrite, always add the date)
>   me.md: who I am, how I make decisions, what I care about
>   voice.md: how I write, with examples I love and examples I hate
>   facts.md: true things about me and the company that agents may say
>   decisions.md: what I decided, when, and why
>   people/: one page per person I work with
>   projects/: one page per project (the goal, the status, what we've tried)

最要紧的文件是 AGENTS.md，因为它告诉智能体该怎么用其他所有东西。大多数智能体工具在每次会话开始时都会找这样一份文件。Claude Code 把它叫 CLAUDE.md，很多其他工具用的是 AGENTS.md，所以先确认你用的工具认哪个名字。

> Before any task, read me.md, voice.md and facts.md.
> If the task names a person or a project, read their page too.
> Never delete anything in this folder. Add new facts with today's date.
> If two files disagree, tell me and ask which one is right.
> If you're unsure whether something is true, ask me instead of guessing.

这个文件夹我会放进 git，这样每次改动都有历史；要是你喜欢当成笔记来读，也可以用 Obsidian 打开。

把内容填满，最快的办法是说话。花二十分钟，大声回答关于你自己和你的业务的问题，让智能体把你说的话归到对应的文件里。

要是不知道从哪儿开口，就让智能体来主持这场对话。

> Interview me so you can fill in me.md, voice.md and facts.md.
> Ask one question at a time and wait for my answer.
> Start with what the business does and who it's for, then how I make decisions, then what I never want said about us.
> Stop after 25 questions and write the files.

你手头其实还堆着好几年的材料，它们早就在描述你了。我会让智能体去看我已发送的邮件，根据这些邮件来写 voice.md，并把真实的句子摘出来当例子。通话记录、旧提案、以前发过的帖子，也是同样的用法。

再往后，这个文件夹得持续长大，否则就会过时，所以每次任务结束，我都会提同一个要求。

> Before you finish, update the brain. What did you learn about me, this project or this person that you'd want to know next time? Add it to the right file with today's date. If something in there is now wrong, fix it and say what changed.

等你不必再把自己重复解释一遍的时候，你就知道它开始起作用了。要是你发现同一件事还得跟智能体讲第二遍，那就说明文件夹里缺了点什么。

有两个习惯，能让这个文件夹长期保持健康。第一，每个文件大概只写一页。智能体每次做任务都会读这些文件，文件越长，里面的内容就越容易被漏掉。哪个写超了一页，我就把它拆成两份。

第二是每周做一次清理，因为事实会过时，文件之间也会开始互相打架。

> Read every file in brain/. List anything that looks out of date, anything two files disagree about, and anything that's written down twice.
> Ask me about each one before you change it.

我还会加一个叫 inbox.md 的文件，用来装白天冒出来的想法。一有念头你就往里面说，到了晚上，智能体再把新的几行归到该去的文件里。

在单次会话内部，记忆同样重要。会话拖得越久，里面就会堆起越多旧指令、走不通的死路和工具输出，回答也会变差。人们把这叫上下文腐烂（context rot）。办法是：比你直觉上想的更频繁地开新会话——而这只有在新会话能从上一回停下的地方接着来时，才行得通。

> We're going to continue this in a new session. Write handoff.md with:
> - what we decided, and why
> - what's finished and what's left
> - the files that matter
> - what we tried that didn't work
> Keep it under one page.

我会一次会话只做一件事；一旦智能体开始重复自己，或忘掉你先前告诉它的事，就新开一个。任务做到一半需要做研究时，我会让智能体派一个子智能体去读材料，回来交一份短报告。它读过的东西不会进你的主会话，回来的只有摘要。

## 3. 自己写技能

技能就是针对一项工作、用白话写成的一页说明。你要是能把一项任务讲给同事听，你就能写一份技能。

不过我不会从一张白纸开始。更好的办法是：先跟你的智能体把这件事做一遍，改到结果正确，然后让它把学到的东西写下来。

> Turn what we just did into a skill. Include:
> - when to use it
> - the steps, in order
> - the checks to run before calling it finished
> - every mistake I corrected you on today
> Keep it to one page and save it as skills/[name]/SKILL.md.

大概会回来这样一份东西，这里用每周团队更新当例子。

> ---
> name: weekly-update
> description: Write the weekly team update. Use when I ask for "the weekly update" or "Friday's update".
> ---
> 1. Read projects/ for anything that changed this week.
> 2. Pull the numbers from metrics/this-week.csv. Never estimate a number, because people forward this email.
> 3. Write it in this order: numbers, wins, problems, what I need.
> 4. Keep it under 250 words and follow voice.md.
>
> Before you finish:
> - Every number matches the CSV.
> - No sentence starts with "Excited to share".
>
> Mistakes to avoid:
> - Nov 14: listed a deal as closed when it was only verbal. Count signed deals only.
> - Nov 21: used last week's CSV. Check the date on the file first.

最该花心思的，是顶上的 description。智能体是否调用这项技能，往往只看这一行，所以我会把你开口要这个活时会说的那些话，写进去。

第一版肯定会出错，这没问题。每次出错，你就纠正它，这条纠正就会变成文件里的新一行。跑个五六次，它做这件事的方式就会跟你一样。

很好的第一个技能，就是你最不喜欢的那项每周任务，因为你会立刻感觉到差别。然后再加上你每天都在做的事，以及只有你知道该怎么做的事。

每项技能最好只对应一件工作，因为一份既写每周更新、又负责开发票的技能，两件事往往都做不好。另外，每项技能最好都写清楚「做完是什么样子」，这样智能体才知道何时该停。

技能也可以是一个文件夹，而让它变好的，常常正是里面多出来的那些文件。三个你喜欢的产出样例，教给智能体的东西，往往比再写一段规则更多；模板或一小段脚本，也可以放在里面。

步骤里我也把原因写进去。「永远不要估算一个数字」是智能体能遵守的规则。「永远不要估算一个数字，因为人们会转发这封邮件」，则能让它在你没想到的情形里，也做出靠谱的判断。

想知道一项技能写没写完，就新开一个会话——里面没有任何先前的对话——然后直接要这个活。如果它只靠这份技能就能把结果做对，它就就绪了。要是你发现自己还在聊天里补充背景，那些背景就该写进文件。

读一读别人已经公开的技能，也值得。他们的工作和你的不一样，我不会照抄他们写的内容，但可以从他们怎么组织一份技能里学到很多。

## 4. 用 evals 来检验

这是最要紧的一部分，也是人们最常跳过的一部分，因为这个词听起来太技术了。

eval 就是给你的智能体做的测试。你交给它一项你已经知道「出色的答案长什么样」的工作，然后给回来的结果打分。接着，你只改配置里的一件事，再跑一遍测试，只有分数升了，才把这次改动留下。

我们大多数人会跳过这一步，凭感觉判断智能体好不好用。跑一个提示词，回答看起来还行，就继续往下。这一招能用，直到你改了点什么，却分不清自己到底是改好了还是改坏了。

第一个 eval，一个下午就能搭起来，我会围绕单一一项技能来做。

动笔写测试之前，先去看你的智能体一直在干什么。打开它最近三十次跑这项工作的记录，把整次会话都看完，包括它中途走过的步骤。每一次，写下通过还是失败，再写一行出了什么问题。

这是最不风光的一步，可最擅长做 evals 的人会告诉你，它也是最重要的一步。看完三十次会话，你会发现同样的四五个失败在反复出现，而这些失败会告诉你，测试必须抓住什么。

先从你已经做过的工作里，收集大约二十个真实案例，比如你回复过的邮件、修过的 bug，或表现不错的帖子。每一个都存下输入，以及一份出色的结果长什么样。

每个案例可以是一个小文件夹。

> evals/weekly-update/cases/2026-10-17/
>   input.md: what I asked for, plus the files it needed
>   great.md: the version I ended up sending
>   notes.md: why this one was good

我会确保至少三分之一的案例是难的，其中再包括几个智能体以前就做错的。如果每个案例都很容易，一切都会通过，你什么也学不到。

接下来你需要一种给结果打分的办法。有些检查简单到写个脚本就行，比如长度、必须出现的事实，或代码能不能通过它自己的测试。其余的，可以用第二个模型来当裁判。

> You are grading [type of work].
> Here is the input, the output, and an example of a great answer.
>
> Answer each question with PASS or FAIL and one sentence of reasoning:
> 1. Is every fact and number correct?
> 2. Does it follow voice.md?
> 3. Does it avoid [the failure I see most often]?
> 4. Would I send this without editing it?
>
> Be strict. If you're unsure, it's a FAIL.

我会用通过或失败，跳过 1 到 5 分的量表。五分里得了三分，并不能告诉你该改什么，两个裁判也很少能就「三分」是什么意思达成一致。三到六个是否题就很好用，每一题都应该来自你读会话时看到的失败。一轮的分数，就是通过的检查所占的百分比。

当裁判的模型，我会跟干活的那个分开，因为模型对自己的产出往往手软。

在信任这个裁判之前，先跟你自己对一对。亲手给十个结果打分，再跟裁判的分数比一比。你俩意见不一致的地方，就去改评分标准，直到大体对得上。

还有第二种打分办法，很适合写作和设计。你把旧产出和新产出一起交给裁判，先不说哪个是哪个，只问哪个更好、为什么。在两样东西里挑一个，比给单一样东西打分更容易，对模型如此，对人也是。

案例和评分器都齐了之后，一条提示词就能把整件事跑完。

> Run the [name] skill on every case in evals/[name]/cases.
> Grade each result with evals/[name]/grader.md, using a different model.
> Write a table of scores to evals/[name]/results/[today].md.
> List the three worst cases and explain why each one failed.
> Then suggest one change to the skill that would fix the most failures.

从这儿开始，日常就很简单。你在技能里改一件事，再跑一遍，分数升了就把改动留下。智能体在真实工作里出错时，你把那个例子加进案例，下次就能被抓住。跑顺了之后，也可以把它排到每天夜里自动跑。

有几个细节，能让这些数字更可信。智能体不会给出两次完全一样的回答，所以每个案例我会跑三次，看看分数散得有多开。一项技能这次通过、下次失败，里面有问题，平均值会把它盖住。

每个分数旁边，我还会写下花费的成本和时间。一项改动只把分数抬了一点点，账单却翻了倍，未必值得留下。

我还会另留五个案例，打磨技能的时候绝不去看。隔几周跑一次，检查这项技能是真的把这件工作做得更好了，而不是只在你那二十个例子上变好了。

同一套测试，也很适合告诉你该删掉什么。配置时间久了会积上多余的步骤，比如多出来的第二轮审查，或几个月前有人加进去的一长份规则文件。你把某一步打开跑一遍 eval，再关掉跑一遍，很快就能知道它还值不值得占这个位置。

而且，有新模型出来时，你可以重新跑一遍测试，自己看它对你的工作到底是不是更好。

等你信任这套测试了，就可以把整个循环交给智能体。正是这一步，会改变工作的手感，因为技能会在你不在场的时候持续变好。这个模式是在 Andrej Karpathy 用它让智能体改进模型的训练代码之后流行起来的，用在一份技能文件上，同样管用。

这套做法故意收得很窄。智能体只能改一个文件，就是那份技能。它要提升的数字只有一个，就是通过率。一次只改一处，跑 eval，数字升了就留下，没升就撤回。

![图 2：只有通过率上升时，智能体才保留这次改动](images/03_fig2_eval_loop.jpg)

智能体绕着这个循环自己转，而它被允许改的，只有那份技能。

> Your job is to improve skills/weekly-update/SKILL.md.
> That is the only file you may edit. Never touch the cases or the grader.
>
> Repeat this up to 20 times:
> 1. Run the eval and record the pass rate.
> 2. Read the failures and pick the most common one.
> 3. Make one small change to the skill that should fix it.
> 4. Run the eval again. If the pass rate went up, commit the change. If it didn't, undo it.
> 5. Add a line to evals/weekly-update/log.md saying what you tried and what happened.
>
> Stop early if the pass rate reaches 95 percent. Then run the five held-back cases once and report the result.

我会下班前把它启动，第二天早上看日志。那条提示词里有两条规则，能让它保持老实。如果智能体能改案例或评分器，它也许会把测试改简单，而不是把技能改好，所以这两样要锁住。最后那些预留的案例，则告诉你技能到底是真的进步了，还是只学会了你的例子。

## 5. 打磨你的品味和行动力

当每个人都能用上同一批模型，大量产出就会开始长得一个样。仍然能把人区分开的，是他们能不能分辨出色的工作和平庸的工作，以及他们决定去攻哪些问题。

品味更好下手，因为你可以把它写下来。

> taste.md
>   Work I love: five examples, with one line each on why
>   Work I hate: five examples, with one line each on why
>   Always: [things I want in everything]
>   Never: [things I cut every time]
>   The bar: I'd put my name on this and send it to someone I respect

这份文件是靠拒绝变好的。每次你把什么东西否掉，就写一句为什么，加进文件。一个月后，它会装着几十条你真正的看法，而你的智能体开工前会把它们全部读完。

从零描述自己的品味很难，所以我会让比较来做这件事。让智能体就同一件事给五个版本，你挑出一个愿意发出去的，再用一句话说其他几个输在哪里。这些句子进文件。

我还会留一个文件夹，专门放别人做出来、你希望是自己做的东西。一张截图，再加一行它好在哪里，就够了，智能体开工前可以把整个文件夹读一遍。

等文件里有了一些历史，你就可以问智能体它看出了什么。

> Read taste.md and the last 20 things I approved or rejected.
> Tell me what my rules seem to be, including any I haven't written down.
> Show me the evidence for each one.

你通常会发现，有那么一两条规则，连你自己都没意识到。

我还会把那份文件交给一个负责审查的智能体，这样把关的就不只是你一个人。

> You are my editor. Read taste.md first.
> Review this work against it and give me a verdict: ship, fix, or start over.
> For each thing that misses the bar, quote the line and name the rule it breaks.
> Do not rewrite anything. Just tell me what's wrong.

行动力（agency）更难写进文件，但可以练。我会先养成的习惯是：把工作里所有让你烦的事情，持续记成一份清单。只要有什么又慢、又得手工做、又坏掉，就加一行。然后每周挑一个最费你时间的，当天下午就让智能体去做一个修复。

这份清单比听起来更重要。很多人手里有很棒的工具，却想不出该让它们干什么；而一个把四十件真实的烦心事写下来的人，不会有这个问题。

另一个习惯是：不接受第一次的「不行」。智能体告诉你某件事做不了时，先让它再给出三条别的路径，然后再接受这个答案。

还有一件事在这儿很有帮助，就是提前规定智能体哪些事可以不问你就做。我会在 AGENTS.md 里列一份短清单：哪些决定它可以自己做，比如容易撤回的事；哪些永远要来问你，比如花钱的，或要发给客户的。没有这份清单的智能体，往往什么都要问，而这让你变慢的程度，比模型本身严重得多。

## 6. 同时跑多个智能体

到这一步，你的配置已经了解你的业务，能按你的方式干活，也能让你看到它是否在进步。下一步很自然，就是一次跑多个智能体。

第一次试，我会给三件互不依赖的任务各写一份简报。每个智能体有自己的工作空间：如果是代码，就是单独的 git worktree（工作树）；其他事情则是单独的文件夹。一个用另一家实验室的模型来跑的审查者，会对照你的品味文件和 evals 检查每个结果，再给你看。你要做的，是读那份摘要，然后决定批准、打回，还是取消。

![图 3：三个智能体干活，一个负责审查，你只看一份摘要](images/04_fig3_manager_review.jpg)

经理智能体把工作分发出去，换一个模型来检查，最后送到你眼前的，只有一份摘要。

要是你以前没用过 worktree：每一个都是项目在独立分支上的一份拷贝，这样三个智能体可以同时改，又不会碰到彼此的文件。

> git worktree add ../myapp-pricing-page -b pricing-page
> git worktree add ../myapp-onboarding -b onboarding
> git worktree add ../myapp-bug-412 -b bug-412

最适合并行的任务，是那些终点清楚、后面还跟着一份 eval 的。偏模糊、特别依赖判断的那件，我会留给自己坐在那儿的那次会话。

你也可以让一个智能体来管理其他智能体。

> Read brain/AGENTS.md and the three briefs in briefs/today/.
> Start one agent per brief, each in its own worktree.
> When an agent finishes, run the matching eval and the taste review.
> Send me one summary: what shipped, what failed, and what needs my decision.
> Do not ask me anything until all three are finished or stuck.

我会从两到三个智能体开始。一旦它们跑起来，先不够用的往往是你自己审查产出的时间，而这个上限，只有一次加一个，你才能摸到。

批量审查会帮上大忙。如果每当一个智能体做完你就去看，你永远没法静下来想事情，所以我会让每一个把自己的进展写进日志文件，一天只看两次。

另外也值得准备一个 backlog 文件夹，里面放你已经写好的简报。智能体做完的时间往往不规律，有了 backlog，经理就可以接着发下一份活，而不用等你。补它的好时机是一天结束时，用口述，趁工作还在脑子里。

你也不必每件事都上最强的模型。规划和审查我会用最强的那个，中间大量的活，则用更快、更便宜的那个。

迟早你会还没到午饭就撞上用量上限，然后开始犹豫要不要加钱。我会问的问题是：你的智能体是在等上限，还是在等你。如果是在等你，再多一份订阅也不会改变什么，更好的简报才会。

如果它们确实是在等上限，我会先加一份另一家实验室的订阅方案，好让审查者和执行者不是同一个模型。然后再给那个承担大部分工作的，加更多席位。顶级方案每个月要好几百美元，叠上十几份就是一笔真金白银的账单，只有在你已经有那么多写清楚、可以往外发的工作时，才划算。

不管最后为哪些工具付钱，我都会把记忆、技能和 evals 留在你自己文件夹里的纯文本文件中。最好的模型一直在变，有了纯文本文件，你可以把当下最好的那个，指向你已经搭起来的一切。

## 7. 接上你的工具，再排上日程

到目前为止，智能体只有你叫它时才工作，而且它只知道文件夹里有的东西。最后一步，是让它够到你工作真正所在的那些地方，并自己开始干。

工具我会一个一个接，先从只读访问邮件和日历开始。大多数智能体工具都有这类插件或连接器清单，其中不少用的是一种叫 MCP（Model Context Protocol）的标准，所以你很少需要自己造什么。每接好一个，就给智能体一个小测试任务，看过结果，再接下一个。

然后挑一件不该再靠你催才发生的工作。晨间简报就是很好的第一件。

> Every weekday at 7:30, read my inbox and my calendar.
> Send me a briefing with:
> - the three emails that need a reply from me, with a draft for each
> - today's meetings, with one line of prep for each
> - anything from yesterday that's still open
> Draft only. Do not send anything.

行得通的模式是：先亲手做一次任务，存成一项技能，再把这项技能排上日程。Grok Bot 把这些叫做 routines。它也可以在浏览器里看你做一次任务，再根据看到的东西起草技能——要是你不喜欢写说明，这是个不错的捷径。

我会搭的第二个 routine，是夜间复盘，也正是它让整套配置会随时间变好。每天结束时，一个智能体去读当天的会话，寻找你纠正过的地方、你问过两遍的事情，以及你亲手做、其实可以写成技能的工作。然后它会针对你的记忆和技能，提出改动建议。

> Every night at 11, read today's sessions.
> List every correction I made, anything I had to ask for twice, and any job I did more than once.
> For each one, propose an exact change to a memory file or a skill.
> Put the proposals in brain/proposed/[date].md. Do not change the real files. I'll approve them in the morning.

有人把这叫做做梦（dreaming）。早上看这些建议只要几分钟，而这意味着你再也不用自己惦记着去更新所有东西。

![图 4：每天夜里，这套配置都会从当天的工作里学习](images/05_fig4_nightly_loop.jpg)

这个循环一天跑一次，你在其中要做的，就是花几分钟批准或驳回它提出的建议。

智能体可以自己行动之后，有两条规则变得更重要。密码和卡号放到工具的保险库（vault）或你的密码管理器里，绝不要出现在对话中。而任何撤不回来的事，比如发送、付款或删除，都要在智能体的说明里加上一条「先问我」的规则。

每个新的 routine，我都会先让它以草稿模式跑头几周：智能体准备好工作，你来按发送。等它的草稿你连续十次都同意了，才可以放手让那一个自己跑。

## 捷径：让你的智能体帮你把这套东西搭起来

上面这一切，你可以亲手搭建；亲手做一遍，你会理解得更深。但起步最快的办法，是让智能体陪你一起完成配置。把下面这段贴进你选好的工具。

> I want to set up a working system for my agents. Do it with me one step at a time, and wait for my answer before you move on.
>
> 1. Create a folder called brain/ with AGENTS.md, me.md, voice.md, facts.md, decisions.md, taste.md and inbox.md, plus the folders people/, projects/, skills/, evals/ and briefs/.
> 2. Write AGENTS.md with these rules: read me.md, voice.md and facts.md before any task. Never delete anything. Date every new fact. Ask me before doing anything that can't be undone.
> 3. Interview me to fill in me.md, voice.md and facts.md. Ask one question at a time, 25 at most.
> 4. Ask me which weekly task I like least. Do it with me once, then save it as a skill in skills/.
> 5. Ask me for ten past examples of that task. Build an eval for it in evals/, with a folder per case and a grader made of pass or fail questions.
> 6. Run the eval once and show me the pass rate.
> 7. Ask me for five things I love and five I can't stand, and write taste.md from my answers.
> 8. If this tool can schedule work, set up a morning briefing that only drafts, and a nightly review that writes its proposals to brain/proposed/.
>
> After each step, tell me what you made and where it is. If you can't do a step in this tool, say so and tell me how to do it by hand.

在这条提示词前面，把整份指南也贴进去，会有帮助，这样智能体就有每一步背后的理由，你问它为什么时，它也能讲得清楚。

## 临走之前

要是你一口气读完了这些，大概会觉得挺多的（我懂这种感觉）。落到实际上，不过是一小把文本文件和几个习惯，而且你不必按顺序、也不必一次全搭完。

让我印象深的是，这份指南的每一部分，其实都是同一招。你把从前只活在脑子里的东西——你想要什么、你知道什么、你怎么做一项工作，或好该是什么样子——写下来，放到智能体读得到的地方。

而且会越做越轻松。第一项技能要花点时间，第十项就会很快，因为到那时，记忆文件夹和品味文件已经在替你解释大半了。

而这些文件会比工具活得更久。过几个月会有更好的模型，大概也会有更好的应用来跑它，你写下来的一切，到那儿同样能用。

我开头说过，大多数人每天都在用 AI，却只用到了它能力的一小部分。我觉得这个差距之所以存在，多半是因为：从聊天窗口走到一套真正能用的配置，这条路一直被留给人们自己去摸。真正有优势的人，用的模型和别人一样，而现在你知道他们在模型周围搭了什么。

如果这份指南你只做一件事，那就今天把记忆文件夹建起来，因为有了它，其他所有事情都会变得更容易。

我看好你。

Greg Isenberg

主持人 @startupideaspod 

写作 gregisenberg.com

跟我们合作：LateCheckout.Agency（打造 AI 原生的产品和组织/工作流/软件），Ideabrowser.com（在这儿找创业点子，真的是免费的），BoringMarketing.com（forward deployed marketing，驻场式营销）
