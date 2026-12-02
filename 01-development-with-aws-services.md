# Domain 1: Development with AWS Services (30%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined <b>a</b>nd <b>assu</b>mes <b>n</b>o <b>earl</b>ier AWS <b>knowl</b>edge. <b>Eve</b>ry <b>serv</b>ice <b>i</b>s <b>expla</b>ined <b>fr</b>om <b>ze</b>ro: <b>wh</b>at <b>i</b>t <b>i</b>s, <b>w</b>hy <b>i</b>t <b>exi</b>sts, <b>h</b>ow <b>i</b>t <b>wor</b>ks, <b>a</b>nd <b>h</b>ow <b>t</b>o <b>cho</b>ose <b>i</b>t. <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>al</b>so <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 15 of the 50 scored questions. The biggest domain.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>wri</b>te <b>applic</b>ation <b>co</b>de <b>th</b>at <b>us</b>es <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices (AWS) <b>we</b>ll: <b>decou</b>pled <b>a</b>nd <b>resil</b>ient <b>desi</b>gns, <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>faces (APIs), <b>Soft</b>ware <b>Develo</b>pment <b>K</b>it (SDK) <b>cal</b>ls, <b>stre</b>ams <b>a</b>nd <b>eve</b>nts, <b>Artif</b>icial <b>Intell</b>igence (AI) <b>serv</b>ices <b>a</b>nd AI-<b>assi</b>sted <b>cod</b>ing, <b>Lam</b>bda <b>funct</b>ions, <b>a</b>nd <b>da</b>ta <b>sto</b>res (<b>espec</b>ially DynamoDB) <b>wi</b>th <b>cach</b>ing.
>
> <b>Ta</b>gs <b>li</b>ke `[also: DOP]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t <b>i</b>s <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>tas</b>ks <b>a</b>nd <b>ski</b>lls](#exam-tasks-and-skills)
- [<b>Ta</b>sk 1.1: <b>Deve</b>lop <b>co</b>de <b>f</b>or <b>applic</b>ations <b>hos</b>ted <b>o</b>n AWS](#task-11-develop-code-for-applications-hosted-on-aws)
- [<b>Ta</b>sk 1.2: <b>Deve</b>lop <b>co</b>de <b>f</b>or AWS <b>Lam</b>bda](#task-12-develop-code-for-aws-lambda)
- [<b>Ta</b>sk 1.3: <b>U</b>se <b>da</b>ta <b>sto</b>res <b>i</b>n <b>applic</b>ation <b>develo</b>pment](#task-13-use-data-stores-in-application-development)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam tasks and skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial AWS <b>Certi</b>fied <b>Devel</b>oper – <b>Assoc</b>iate (DVA-C03) <b>ex</b>am <b>gui</b>de (<b>i</b>n <b>u</b>se <b>fr</b>om <b>Dece</b>mber 1, 2026; DVA-C02 <b>en</b>ds <b>Nove</b>mber 30, 2026). <b>Exa</b>ct <b>word</b>ing: https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html

### Task 1.1: Develop code for applications hosted on AWS
- **1.1.1** <b>Iden</b>tify <b>tigh</b>tly <b>a</b>nd <b>loos</b>ely <b>coup</b>led <b>syst</b>ems; <b>deco</b>uple <b>compo</b>nents <b>wi</b>th AWS <b>serv</b>ices.
- **1.1.2** <b>Cho</b>ose <b>synchr</b>onous <b>v</b>s <b>asynch</b>ronous <b>patt</b>erns (API <b>Gate</b>way <b>sy</b>nc, <b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice [SQS] <b>asy</b>nc, EventBridge <b>eve</b>nt-<b>dri</b>ven).
- **1.1.3** <b>Bui</b>ld <b>fau</b>lt-<b>tole</b>rant, <b>resil</b>ient <b>ap</b>ps (<b>ret</b>ry <b>wi</b>th <b>back</b>off, <b>grac</b>eful <b>degrad</b>ation).
- **1.1.4** <b>Cre</b>ate, <b>ext</b>end <b>a</b>nd <b>main</b>tain APIs (<b>requ</b>est/<b>resp</b>onse <b>transfor</b>mations, <b>valid</b>ation <b>rul</b>es).
- **1.1.5** <b>Wri</b>te <b>co</b>de <b>th</b>at <b>cal</b>ls AWS <b>serv</b>ices <b>wi</b>th APIs <b>a</b>nd <b>Soft</b>ware <b>Develo</b>pment <b>Ki</b>ts (SDKs).
- **1.1.6** <b>Man</b>age <b>strea</b>ming <b>da</b>ta <b>wi</b>th AWS <b>serv</b>ices.
- **1.1.7** <b>Seria</b>lize <b>a</b>nd <b>deseri</b>alize <b>da</b>ta <b>t</b>o <b>integ</b>rate <b>wi</b>th AWS <b>serv</b>ices.
- **1.1.8** <b>Imple</b>ment <b>eve</b>nt-<b>dri</b>ven <b>patt</b>erns (EventBridge, <b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice [S3] <b>Eve</b>nt <b>Notific</b>ations, SQS, <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice [SNS]).
- **1.1.9** <b>U</b>se AI-<b>assi</b>sted <b>develo</b>pment <b>too</b>ls (<b>sp</b>ec-<b>dri</b>ven <b>gener</b>ation, <b>autom</b>ated <b>revi</b>ews, <b>co</b>de <b>compl</b>etion, <b>refact</b>oring, <b>secu</b>rity <b>scan</b>ning).
- **1.1.10** <b>Integ</b>rate <b>mana</b>ged AWS AI <b>serv</b>ices <b>in</b>to <b>applic</b>ations.

### Task 1.2: Develop code for AWS Lambda
- **1.2.1** <b>Gi</b>ve <b>Lam</b>bda <b>acc</b>ess <b>t</b>o <b>priv</b>ate <b>resou</b>rces <b>i</b>n <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>uds (VPCs).
- **1.2.2** <b>Confi</b>gure <b>enviro</b>nment <b>varia</b>bles <b>a</b>nd <b>param</b>eters (<b>mem</b>ory, <b>concur</b>rency, <b>time</b>out, <b>runt</b>ime, <b>hand</b>ler, <b>lay</b>ers, <b>exten</b>sions).
- **1.2.3** <b>Han</b>dle <b>eve</b>nt <b>lifec</b>ycles <b>a</b>nd <b>err</b>ors (<b>destin</b>ations, <b>de</b>ad-<b>let</b>ter <b>que</b>ues).
- **1.2.4** <b>Integ</b>rate <b>Lam</b>bda <b>wi</b>th <b>serv</b>ices <b>v</b>ia <b>co</b>de, <b>eve</b>nt <b>sou</b>rce <b>mapp</b>ings <b>a</b>nd <b>destin</b>ations (API <b>Gate</b>way, DynamoDB).

### Task 1.3: Use data stores during application development
- **1.3.1** <b>Man</b>age <b>da</b>ta <b>lifec</b>ycles (S3 <b>Lifec</b>ycle, <b>Ti</b>me <b>T</b>o <b>Li</b>ve [TTL], <b>reten</b>tion <b>peri</b>ods).
- **1.3.2** <b>Cho</b>ose <b>da</b>ta <b>sto</b>res (ElastiCache, DynamoDB, S3, <b>Relat</b>ional <b>Data</b>base <b>Serv</b>ice [RDS]) <b>b</b>y <b>acc</b>ess <b>patt</b>ern.
- **1.3.3** <b>Cho</b>ose <b>cach</b>ing <b>f</b>or <b>t</b>he <b>cho</b>sen <b>da</b>ta <b>sto</b>re.
- **1.3.4** <b>Confi</b>gure DynamoDB (<b>hi</b>gh-<b>cardin</b>ality <b>parti</b>tion <b>ke</b>ys, <b>consis</b>tency, <b>que</b>ry <b>v</b>s <b>sc</b>an, <b>ke</b>ys, <b>attri</b>butes, <b>inde</b>xes).

---

## Task 1.1: Develop code for applications hosted on AWS

### Decoupling services at a glance (skills 1.1.1, 1.1.2, 1.1.8) `[also: SAA, DOP]`

**Tight vs loose coupling.** <b>T</b>wo <b>pie</b>ces <b>o</b>f <b>soft</b>ware <b>a</b>re **tightly coupled** <b>wh</b>en <b>o</b>ne <b>cal</b>ls <b>t</b>he <b>oth</b>er <b>dire</b>ctly <b>a</b>nd <b>can</b>not <b>wo</b>rk <b>with</b>out <b>i</b>t. <b>Thi</b>nk <b>o</b>f <b>a</b> <b>wai</b>ter <b>w</b>ho <b>wal</b>ks <b>eve</b>ry <b>ord</b>er <b>stra</b>ight <b>in</b>to <b>t</b>he <b>kitc</b>hen <b>a</b>nd <b>sta</b>nds <b>the</b>re <b>unt</b>il <b>t</b>he <b>di</b>sh <b>i</b>s <b>rea</b>dy: <b>i</b>f <b>t</b>he <b>kitc</b>hen <b>i</b>s <b>sl</b>ow <b>o</b>r <b>clo</b>sed, <b>t</b>he <b>wai</b>ter <b>i</b>s <b>stu</b>ck, <b>a</b>nd <b>i</b>f <b>t</b>en <b>tab</b>les <b>ord</b>er <b>a</b>t <b>on</b>ce <b>t</b>he <b>kitc</b>hen <b>i</b>s <b>overwh</b>elmed. <b>Th</b>ey <b>a</b>re **loosely coupled** <b>wh</b>en <b>somet</b>hing <b>si</b>ts <b>i</b>n <b>betw</b>een, <b>li</b>ke <b>a</b>n <b>ord</b>er <b>tic</b>ket <b>ra</b>il. <b>T</b>he <b>wai</b>ter <b>cli</b>ps <b>a</b> <b>tic</b>ket <b>a</b>nd <b>go</b>es <b>ba</b>ck <b>t</b>o <b>t</b>he <b>flo</b>or; <b>t</b>he <b>co</b>ok <b>tak</b>es <b>tick</b>ets <b>a</b>t <b>the</b>ir <b>o</b>wn <b>pa</b>ce; <b>i</b>f <b>t</b>he <b>co</b>ok <b>i</b>s <b>o</b>ut <b>f</b>or <b>t</b>en <b>minu</b>tes <b>t</b>he <b>tick</b>ets <b>sim</b>ply <b>wa</b>it. <b>I</b>n AWS <b>t</b>he "<b>tic</b>ket <b>ra</b>il" <b>i</b>s <b>a</b> <b>mana</b>ged <b>serv</b>ice (<b>a</b> <b>que</b>ue, <b>a</b> <b>top</b>ic, <b>a</b>n <b>eve</b>nt <b>b</b>us, <b>a</b> <b>str</b>eam). <b>Decou</b>pling <b>giv</b>es <b>y</b>ou <b>thr</b>ee <b>thi</b>ngs: **resilience** (<b>o</b>ne <b>pa</b>rt <b>fail</b>ing <b>do</b>es <b>n</b>ot <b>ta</b>ke <b>do</b>wn <b>t</b>he <b>oth</b>ers), **scalability** (<b>ea</b>ch <b>si</b>de <b>sca</b>les <b>indepen</b>dently) <b>a</b>nd **spike absorption** (<b>a</b> <b>bur</b>st <b>o</b>f <b>requ</b>ests <b>wai</b>ts <b>i</b>n <b>li</b>ne <b>inst</b>ead <b>o</b>f <b>cras</b>hing <b>t</b>he <b>back</b>end).

**Synchronous vs asynchronous.** <b>I</b>n <b>a</b> **synchronous** <b>ca</b>ll <b>t</b>he <b>cal</b>ler <b>sen</b>ds <b>a</b> <b>requ</b>est <b>a</b>nd **waits** <b>f</b>or <b>t</b>he <b>ans</b>wer (<b>a</b> <b>pho</b>ne <b>ca</b>ll). <b>I</b>n <b>a</b>n **asynchronous** <b>ca</b>ll <b>t</b>he <b>cal</b>ler <b>han</b>ds <b>ov</b>er <b>t</b>he <b>wo</b>rk <b>a</b>nd **continues** (<b>a</b> <b>te</b>xt <b>mess</b>age); <b>t</b>he <b>res</b>ult, <b>i</b>f <b>a</b>ny, <b>com</b>es <b>lat</b>er. <b>U</b>se <b>synchr</b>onous <b>wh</b>en <b>t</b>he <b>us</b>er <b>nee</b>ds <b>t</b>he <b>ans</b>wer <b>rig</b>ht <b>n</b>ow <b>a</b>nd <b>t</b>he <b>wo</b>rk <b>i</b>s <b>fa</b>st. <b>U</b>se <b>asynch</b>ronous <b>wh</b>en <b>t</b>he <b>wo</b>rk <b>i</b>s <b>sl</b>ow, <b>bur</b>sty, <b>o</b>r <b>t</b>he <b>us</b>er <b>do</b>es <b>n</b>ot <b>ne</b>ed <b>t</b>he <b>res</b>ult <b>immedi</b>ately.

**The services you choose from.** <b>Ea</b>ch <b>o</b>ne <b>i</b>s <b>a</b> <b>diffe</b>rent <b>ki</b>nd <b>o</b>f "<b>tic</b>ket <b>ra</b>il":

| <b>Serv</b>ice | <b>Mod</b>el | <b>Deli</b>very | <b>Orde</b>ring | <b>U</b>se <b>wh</b>en |
|---|---|---|---|---|
| **SQS standard** | <b>Que</b>ue (<b>consu</b>mers <b>pu</b>ll) | <b>A</b>t <b>lea</b>st <b>on</b>ce | <b>Be</b>st <b>eff</b>ort | <b>Buf</b>fer <b>wo</b>rk, <b>abs</b>orb <b>spi</b>kes, <b>o</b>ne <b>cons</b>umer <b>p</b>er <b>mess</b>age |
| **SQS First-In, First-Out (FIFO)** | <b>Que</b>ue (<b>pu</b>ll) | <b>Exac</b>tly-<b>on</b>ce <b>proce</b>ssing (<b>ded</b>up 5 <b>m</b>in) | <b>P</b>er <b>mess</b>age <b>gro</b>up | <b>Orde</b>red <b>proce</b>ssing <b>p</b>er <b>ent</b>ity |
| **SNS** | <b>P</b>ub/<b>s</b>ub (<b>pus</b>hes <b>t</b>o <b>subscr</b>ibers) | <b>A</b>t <b>lea</b>st <b>on</b>ce, <b>retr</b>ies <b>p</b>er <b>prot</b>ocol | FIFO <b>top</b>ics <b>on</b>ly | <b>F</b>an-<b>o</b>ut <b>t</b>o <b>ma</b>ny <b>subscr</b>ibers |
| **EventBridge** | <b>Eve</b>nt <b>b</b>us + <b>rul</b>es (<b>pu</b>sh) | <b>A</b>t <b>lea</b>st <b>on</b>ce, <b>retr</b>ies 24 <b>h</b> | <b>N</b>o | <b>Cont</b>ent-<b>bas</b>ed <b>rout</b>ing, AWS/SaaS <b>eve</b>nts, <b>sched</b>ules |
| **Kinesis Data Streams** | <b>Str</b>eam (<b>pu</b>ll, <b>rep</b>lay) | <b>A</b>t <b>lea</b>st <b>on</b>ce | <b>P</b>er <b>sha</b>rd (<b>parti</b>tion <b>k</b>ey) | <b>Re</b>al-<b>ti</b>me <b>orde</b>red <b>stre</b>ams, <b>mult</b>iple <b>consu</b>mers, <b>rep</b>lay |
| **Step Functions** | <b>Orchest</b>ration (<b>stat</b>eful) | <b>Exac</b>tly <b>on</b>ce (<b>Stan</b>dard) | <b>Defi</b>ned <b>b</b>y <b>work</b>flow | <b>Mul</b>ti-<b>st</b>ep <b>proce</b>sses <b>wi</b>th <b>retr</b>ies, <b>branc</b>hing, <b>appro</b>vals |
| **API Gateway → Lambda** | <b>Synchr</b>onous <b>requ</b>est/<b>resp</b>onse | <b>n</b>/<b>a</b> | <b>n</b>/<b>a</b> | <b>Cli</b>ent <b>nee</b>ds <b>immed</b>iate <b>ans</b>wer |

("<b>A</b>t <b>lea</b>st <b>on</b>ce" <b>mea</b>ns <b>a</b> <b>mess</b>age <b>c</b>an <b>occasi</b>onally <b>arr</b>ive <b>twi</b>ce, <b>s</b>o <b>yo</b>ur <b>co</b>de <b>mu</b>st <b>tole</b>rate <b>dupli</b>cates. "<b>Exac</b>tly <b>on</b>ce" <b>mea</b>ns <b>n</b>o <b>dupli</b>cates <b>wit</b>hin <b>t</b>he <b>ded</b>up <b>win</b>dow.)

- **Sync vs async decision**: <b>i</b>f <b>t</b>he <b>cli</b>ent <b>mu</b>st <b>wa</b>it <b>f</b>or <b>t</b>he <b>res</b>ult <b>a</b>nd <b>i</b>t <b>i</b>s <b>fa</b>st (< 29 <b>s</b>, API <b>Gate</b>way's <b>lim</b>it), <b>u</b>se <b>a</b> <b>synchr</b>onous API. <b>I</b>f <b>i</b>t <b>i</b>s <b>sl</b>ow, <b>bur</b>sty, <b>o</b>r <b>t</b>he <b>cli</b>ent <b>do</b>es <b>n</b>ot <b>ne</b>ed <b>t</b>he <b>res</b>ult <b>n</b>ow → <b>acc</b>ept <b>t</b>he <b>requ</b>est, <b>enqu</b>eue <b>i</b>t (SQS) <b>o</b>r <b>em</b>it <b>a</b>n <b>eve</b>nt (EventBridge), <b>a</b>nd <b>ret</b>urn **202 Accepted** <b>pl</b>us <b>a</b>n ID; <b>t</b>he <b>cli</b>ent <b>pol</b>ls <b>wi</b>th <b>th</b>at ID <b>o</b>r <b>rece</b>ives <b>a</b> WebSocket/<b>notifi</b>cation <b>wh</b>en <b>do</b>ne.
- **Fan-out** <b>mea</b>ns <b>o</b>ne <b>mess</b>age <b>goi</b>ng <b>t</b>o <b>ma</b>ny <b>recei</b>vers: <b>a</b>n SNS <b>top</b>ic → <b>seve</b>ral SQS <b>que</b>ues (<b>ea</b>ch <b>cons</b>umer <b>proce</b>sses <b>indepen</b>dently <b>a</b>t <b>i</b>ts <b>o</b>wn <b>spe</b>ed), <b>o</b>r <b>a</b>n EventBridge <b>ru</b>le <b>wi</b>th <b>mult</b>iple <b>targ</b>ets.
- **Choreography vs orchestration**: <b>choreo</b>graphy = <b>serv</b>ices <b>rea</b>ct <b>t</b>o <b>ea</b>ch <b>oth</b>er's <b>eve</b>nts <b>wi</b>th <b>nob</b>ody <b>i</b>n <b>cha</b>rge (EventBridge), <b>li</b>ke <b>danc</b>ers <b>w</b>ho <b>ea</b>ch <b>kn</b>ow <b>the</b>ir <b>c</b>ue. <b>Orchest</b>ration = <b>o</b>ne <b>cent</b>ral <b>coordi</b>nator <b>tel</b>ls <b>ea</b>ch <b>serv</b>ice <b>wh</b>at <b>t</b>o <b>d</b>o <b>a</b>nd <b>tra</b>cks <b>prog</b>ress (<b>St</b>ep <b>Funct</b>ions), <b>li</b>ke <b>a</b> <b>condu</b>ctor.

**Exam traps**
- "<b>Cli</b>ent <b>nee</b>ds <b>t</b>he <b>ans</b>wer <b>immedi</b>ately" → <b>synchr</b>onous. "<b>Abs</b>orb <b>traf</b>fic <b>spi</b>kes / <b>prot</b>ect <b>a</b> <b>sl</b>ow <b>back</b>end" → <b>p</b>ut <b>a</b>n **SQS queue** <b>i</b>n <b>fro</b>nt.
- "<b>O</b>ne <b>eve</b>nt, <b>ma</b>ny <b>indepe</b>ndent <b>consu</b>mers" → **SNS fan-out** (<b>o</b>r EventBridge), <b>n</b>ot <b>a</b> <b>sin</b>gle <b>que</b>ue (<b>a</b> <b>que</b>ue <b>mess</b>age <b>i</b>s <b>cons</b>umed <b>b</b>y <b>o</b>ne <b>wor</b>ker).
- "<b>Mul</b>ti-<b>st</b>ep <b>proc</b>ess <b>wi</b>th <b>branc</b>hing <b>a</b>nd <b>retr</b>ies" → **Step Functions**, <b>n</b>ot <b>Lamb</b>das <b>call</b>ing <b>ea</b>ch <b>oth</b>er.

### Amazon SQS for developers (skills 1.1.1, 1.1.2) `[also: SAA, DOP]`

**What it is.** <b>Ama</b>zon <b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice (SQS) <b>i</b>s <b>a</b> **managed message queue**: <b>a</b> <b>mail</b>box <b>betw</b>een <b>a</b> <b>prod</b>ucer (<b>sen</b>ds <b>mess</b>ages) <b>a</b>nd <b>a</b> <b>cons</b>umer (<b>proce</b>sses <b>th</b>em). <b>I</b>t <b>exi</b>sts <b>s</b>o <b>t</b>he <b>t</b>wo <b>sid</b>es <b>d</b>o <b>n</b>ot <b>ne</b>ed <b>t</b>o <b>b</b>e <b>u</b>p, <b>o</b>r <b>fa</b>st, <b>a</b>t <b>t</b>he <b>sa</b>me <b>ti</b>me. <b>Mess</b>ages <b>a</b>re <b>sto</b>red <b>redund</b>antly <b>unt</b>il <b>a</b> <b>cons</b>umer <b>proce</b>sses <b>a</b>nd <b>dele</b>tes <b>th</b>em. <b>The</b>re <b>a</b>re <b>n</b>o <b>serv</b>ers <b>t</b>o <b>r</b>un.

**How it works internally.**
1. <b>A</b> <b>prod</b>ucer <b>cal</b>ls `SendMessage` (<b>o</b>r `SendMessageBatch`, <b>u</b>p <b>t</b>o 10 <b>p</b>er <b>ca</b>ll). <b>T</b>he <b>mess</b>age <b>si</b>ts <b>i</b>n <b>t</b>he <b>que</b>ue.
2. <b>A</b> <b>cons</b>umer <b>cal</b>ls `ReceiveMessage` (<b>u</b>p <b>t</b>o 10 <b>mess</b>ages <b>p</b>er <b>ca</b>ll). SQS <b>do</b>es **not** <b>ha</b>nd <b>t</b>he <b>mess</b>age <b>ov</b>er <b>perman</b>ently: <b>i</b>t <b>mak</b>es <b>i</b>t **invisible** <b>t</b>o <b>oth</b>er <b>consu</b>mers <b>f</b>or <b>t</b>he **visibility timeout** (<b>a</b> <b>lo</b>ck <b>tim</b>er) <b>a</b>nd <b>retu</b>rns <b>a</b> **receipt handle** (<b>a</b> <b>tic</b>ket <b>f</b>or <b>th</b>at <b>spec</b>ific <b>rece</b>ipt).
3. <b>Wh</b>en <b>proce</b>ssing <b>succ</b>eeds, <b>t</b>he <b>cons</b>umer <b>cal</b>ls `DeleteMessage` (<b>o</b>r `DeleteMessageBatch`) <b>wi</b>th <b>t</b>he <b>rece</b>ipt <b>han</b>dle. <b>T</b>he <b>mess</b>age <b>i</b>s <b>go</b>ne <b>f</b>or <b>go</b>od.
4. <b>I</b>f <b>t</b>he <b>cons</b>umer <b>cras</b>hes <b>o</b>r <b>i</b>s <b>t</b>oo <b>sl</b>ow, <b>t</b>he <b>tim</b>er <b>expi</b>res, <b>t</b>he <b>mess</b>age <b>beco</b>mes <b>visi</b>ble <b>aga</b>in <b>a</b>nd <b>anot</b>her <b>cons</b>umer <b>ge</b>ts <b>i</b>t. <b>Th</b>at <b>i</b>s <b>w</b>hy <b>deli</b>very <b>i</b>s "<b>a</b>t <b>lea</b>st <b>on</b>ce". <b>Whi</b>le <b>sti</b>ll <b>work</b>ing, <b>a</b> <b>cons</b>umer <b>c</b>an <b>ca</b>ll `ChangeMessageVisibility` <b>t</b>o <b>ext</b>end <b>t</b>he <b>lo</b>ck. `PurgeQueue` <b>dele</b>tes <b>every</b>thing.

**Polling.** `ReceiveMessage` <b>wi</b>th `WaitTimeSeconds` <b>u</b>p <b>t</b>o 20 <b>i</b>s **long polling**: SQS <b>wai</b>ts <b>unt</b>il <b>a</b> <b>mess</b>age <b>arri</b>ves (<b>o</b>r 20 <b>s</b> <b>pa</b>ss) <b>bef</b>ore <b>answe</b>ring, <b>inst</b>ead <b>o</b>f <b>repl</b>ying "<b>emp</b>ty" <b>insta</b>ntly (<b>sho</b>rt <b>poll</b>ing). <b>Lo</b>ng <b>poll</b>ing <b>cu</b>ts <b>emp</b>ty <b>respo</b>nses, API <b>cal</b>ls <b>a</b>nd <b>co</b>st, <b>s</b>o <b>i</b>t <b>i</b>s <b>t</b>he <b>defa</b>ult <b>recomme</b>ndation. `MessageAttributeNames` <b>sele</b>cts <b>whi</b>ch <b>meta</b>data <b>t</b>o <b>ret</b>urn, <b>a</b>nd `VisibilityTimeout` <b>o</b>n <b>t</b>he <b>ca</b>ll <b>overr</b>ides <b>t</b>he <b>que</b>ue <b>defa</b>ult.

**Key settings and limits.**
- **Visibility timeout**: <b>defa</b>ult 30 <b>s</b>, <b>m</b>ax 12 <b>h</b>. <b>S</b>et <b>i</b>t ≥ <b>yo</b>ur <b>proce</b>ssing <b>ti</b>me; <b>wh</b>en <b>Lam</b>bda <b>cons</b>umes <b>t</b>he <b>que</b>ue, <b>s</b>et <b>i</b>t ≥ **6× the function timeout**.
- **Retention**: 1 <b>m</b>in–14 <b>da</b>ys (<b>defa</b>ult 4 <b>da</b>ys). <b>Aft</b>er <b>th</b>at, <b>unproc</b>essed <b>mess</b>ages <b>a</b>re <b>dele</b>ted.
- **Delay**: 0–15 <b>m</b>in, <b>hid</b>es <b>n</b>ew <b>mess</b>ages <b>f</b>or <b>a</b> <b>whi</b>le. <b>S</b>et <b>p</b>er <b>que</b>ue (**delay queue**) <b>o</b>r <b>p</b>er <b>mess</b>age (**message timer**).
- **Max message size**: **1 MiB** (<b>form</b>erly 256 KB). <b>F</b>or <b>lar</b>ger <b>payl</b>oads <b>u</b>se <b>t</b>he **Extended Client Library**, <b>whi</b>ch <b>sto</b>res <b>t</b>he <b>bo</b>dy <b>i</b>n S3 <b>a</b>nd <b>pu</b>ts <b>a</b> <b>poin</b>ter <b>i</b>n <b>t</b>he <b>mess</b>age.
- **Message attributes**: <b>meta</b>data <b>k</b>ey/<b>val</b>ues (<b>u</b>p <b>t</b>o 10) <b>carr</b>ied <b>bes</b>ide <b>t</b>he <b>bo</b>dy, <b>read</b>able <b>with</b>out <b>pars</b>ing <b>t</b>he <b>bo</b>dy.
- **Dead-Letter Queue (DLQ)**: <b>a</b> <b>sec</b>ond <b>que</b>ue <b>th</b>at <b>rece</b>ives <b>mess</b>ages <b>th</b>at <b>fai</b>led <b>t</b>oo <b>oft</b>en. <b>Y</b>ou <b>s</b>et `maxReceiveCount` (<b>h</b>ow <b>ma</b>ny <b>rece</b>ives <b>bef</b>ore <b>giv</b>ing <b>u</b>p) <b>a</b>nd <b>c</b>an **redrive** <b>mess</b>ages <b>ba</b>ck <b>lat</b>er. <b>Th</b>is <b>isol</b>ates "<b>poi</b>son" <b>mess</b>ages <b>th</b>at <b>wou</b>ld <b>other</b>wise <b>lo</b>op <b>fore</b>ver.
- **Encryption**: <b>Ser</b>ver-<b>Si</b>de <b>Encry</b>ption <b>wi</b>th SQS-<b>own</b>ed <b>ke</b>ys (SSE-SQS) <b>o</b>r <b>wi</b>th <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice <b>ke</b>ys (SSE-KMS); <b>pl</b>us <b>a</b>n **access policy** <b>contro</b>lling <b>w</b>ho <b>m</b>ay <b>se</b>nd/<b>rece</b>ive.

**Standard vs FIFO.** <b>Stan</b>dard <b>que</b>ues <b>ha</b>ve <b>nea</b>rly <b>unlim</b>ited <b>throu</b>ghput, <b>a</b>t-<b>lea</b>st-<b>on</b>ce <b>deli</b>very <b>a</b>nd <b>be</b>st-<b>eff</b>ort <b>ord</b>er. **FIFO** <b>que</b>ues <b>ke</b>ep <b>str</b>ict <b>ord</b>er <b>a</b>nd <b>avo</b>id <b>dupli</b>cates:
- `MessageGroupId` <b>defi</b>nes <b>t</b>he **ordering scope**: <b>mess</b>ages <b>wi</b>th <b>t</b>he <b>sa</b>me <b>gro</b>up ID <b>a</b>re <b>proce</b>ssed <b>i</b>n <b>ord</b>er, <b>o</b>ne <b>a</b>t <b>a</b> <b>ti</b>me, <b>whi</b>le <b>diffe</b>rent <b>gro</b>ups <b>r</b>un <b>i</b>n <b>para</b>llel. (<b>U</b>se <b>cust</b>omer ID <b>o</b>r <b>ord</b>er ID <b>a</b>s <b>gro</b>up.)
- `MessageDeduplicationId`, <b>o</b>r **content-based deduplication** (SQS <b>has</b>hes <b>t</b>he <b>bo</b>dy), <b>dro</b>ps <b>dupli</b>cates <b>se</b>nt <b>wit</b>hin 5 <b>minu</b>tes.
- <b>Throu</b>ghput: 300 <b>Transa</b>ctions <b>P</b>er <b>Sec</b>ond (TPS) <b>p</b>er API <b>act</b>ion (3,000 <b>mess</b>ages/<b>s</b> <b>wi</b>th <b>batc</b>hing), <b>a</b>nd **high-throughput mode** <b>rai</b>ses <b>th</b>is <b>mu</b>ch <b>furt</b>her.

**Patterns.** <b>Ma</b>ke <b>consu</b>mers **idempotent** (<b>runn</b>ing <b>t</b>he <b>sa</b>me <b>mess</b>age <b>twi</b>ce <b>giv</b>es <b>t</b>he <b>sa</b>me <b>res</b>ult, <b>e</b>.<b>g</b>. <b>che</b>ck "<b>alre</b>ady <b>proce</b>ssed?" <b>bef</b>ore <b>act</b>ing) <b>beca</b>use <b>deli</b>very <b>i</b>s <b>a</b>t <b>lea</b>st <b>on</b>ce. <b>U</b>se <b>batc</b>hing <b>a</b>nd <b>lo</b>ng <b>poll</b>ing <b>f</b>or <b>co</b>st. <b>Ala</b>rm <b>o</b>n <b>t</b>he DLQ's `ApproximateNumberOfMessagesVisible` <b>s</b>o <b>some</b>one <b>noti</b>ces <b>fail</b>ures. <b>Tempo</b>rary <b>que</b>ues <b>c</b>an <b>imple</b>ment <b>requ</b>est/<b>resp</b>onse.

**Exam traps**
- "<b>Mess</b>ages <b>proce</b>ssed <b>twi</b>ce" → <b>visib</b>ility <b>time</b>out <b>t</b>oo <b>sho</b>rt, <b>mess</b>age <b>n</b>ot <b>dele</b>ted, <b>o</b>r <b>cons</b>umer <b>n</b>ot <b>idemp</b>otent.
- "<b>Red</b>uce <b>emp</b>ty <b>rece</b>ives <b>a</b>nd <b>co</b>st" → **long polling** (`WaitTimeSeconds` = 20).
- "<b>Del</b>ay <b>proce</b>ssing <b>o</b>f <b>ea</b>ch <b>mess</b>age <b>b</b>y 5 <b>minu</b>tes" → **delay queue / message timer**.
- "<b>Payl</b>oad <b>i</b>s 5 MB" → **S3 + pointer** (<b>Exte</b>nded <b>Cli</b>ent <b>Libr</b>ary).
- "<b>Str</b>ict <b>ord</b>er <b>p</b>er <b>cust</b>omer" → **FIFO with MessageGroupId = customer**.

### Amazon SNS for developers (skill 1.1.8) `[also: SAA]`

**What it is.** <b>Ama</b>zon <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice (SNS) <b>i</b>s <b>a</b> **publish/subscribe** (<b>p</b>ub/<b>s</b>ub) <b>serv</b>ice: <b>a</b> **topic** <b>i</b>s <b>li</b>ke <b>a</b> <b>rad</b>io <b>chan</b>nel. <b>A</b> <b>publi</b>sher <b>sen</b>ds <b>o</b>ne <b>mess</b>age <b>t</b>o <b>t</b>he <b>top</b>ic <b>a</b>nd SNS **pushes a copy to every subscriber**. <b>Unl</b>ike SQS, <b>whe</b>re <b>o</b>ne <b>cons</b>umer <b>tak</b>es <b>ea</b>ch <b>mess</b>age, SNS <b>broad</b>casts. <b>I</b>t <b>exi</b>sts <b>t</b>o <b>f</b>an <b>o</b>ne <b>eve</b>nt <b>o</b>ut <b>t</b>o <b>ma</b>ny <b>indepe</b>ndent <b>recei</b>vers <b>with</b>out <b>t</b>he <b>publi</b>sher <b>know</b>ing <b>w</b>ho <b>th</b>ey <b>a</b>re.

**How it works.**
- `Publish` <b>sen</b>ds <b>t</b>o <b>a</b> <b>top</b>ic <b>b</b>y <b>i</b>ts <b>Ama</b>zon <b>Reso</b>urce <b>Na</b>me (ARN, <b>t</b>he <b>uni</b>que ID <b>o</b>f <b>a</b>ny AWS <b>thi</b>ng), <b>o</b>r <b>dire</b>ctly <b>t</b>o <b>a</b> <b>pho</b>ne <b>num</b>ber/<b>endp</b>oint; `PublishBatch` <b>sen</b>ds <b>u</b>p <b>t</b>o 10.
- `Subscribe` <b>atta</b>ches <b>a</b>n <b>endp</b>oint <b>t</b>o <b>a</b> <b>top</b>ic. **Protocols**: SQS, <b>Lam</b>bda, HTTP/<b>S</b>, <b>ema</b>il, SMS, <b>mob</b>ile <b>pu</b>sh, <b>Fire</b>hose. SNS <b>retr</b>ies <b>deli</b>very <b>p</b>er <b>prot</b>ocol.
- **Subscription filter policies** <b>l</b>et <b>ea</b>ch <b>subsc</b>riber <b>rece</b>ive <b>on</b>ly <b>matc</b>hing <b>mess</b>ages. <b>A</b> <b>pol</b>icy <b>i</b>s JSON <b>matc</b>hed <b>agai</b>nst **message attributes** <b>o</b>r <b>t</b>he **message body**, <b>wi</b>th <b>opera</b>tors: <b>exa</b>ct <b>mat</b>ch, <b>pre</b>fix, <b>nume</b>ric, <b>anyt</b>hing-<b>b</b>ut, <b>exi</b>sts. <b>With</b>out <b>filt</b>ers <b>eve</b>ry <b>subsc</b>riber <b>ge</b>ts <b>every</b>thing.
- **Raw message delivery**: <b>b</b>y <b>defa</b>ult SNS <b>wra</b>ps <b>t</b>he <b>payl</b>oad <b>i</b>n <b>a</b> JavaScript <b>Obj</b>ect <b>Nota</b>tion (JSON) <b>enve</b>lope (<b>wi</b>th `Message`, `TopicArn` <b>a</b>nd <b>s</b>o <b>o</b>n). <b>Wi</b>th <b>r</b>aw <b>deli</b>very <b>t</b>o SQS/HTTP <b>t</b>he <b>subsc</b>riber <b>ge</b>ts <b>on</b>ly <b>t</b>he <b>orig</b>inal <b>bo</b>dy.
- **FIFO topics** <b>gi</b>ve <b>orde</b>red <b>f</b>an-<b>o</b>ut <b>t</b>o SQS FIFO <b>que</b>ues.
- **DLQ per subscription** <b>catc</b>hes <b>mess</b>ages SNS <b>cou</b>ld <b>n</b>ot <b>deli</b>ver.
- **Message data protection** <b>dete</b>cts/<b>mas</b>ks <b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation (PII) <b>i</b>n <b>mess</b>ages. **Delivery status logging** <b>reco</b>rds <b>succ</b>ess/<b>fail</b>ure.

**The classic design: SNS + SQS fan-out.** <b>Publ</b>ish <b>on</b>ce <b>t</b>o <b>a</b> <b>top</b>ic; <b>ea</b>ch <b>te</b>am's SQS <b>que</b>ue <b>subsc</b>ribes (<b>wi</b>th <b>i</b>ts <b>o</b>wn <b>fil</b>ter). <b>Eve</b>ry <b>te</b>am <b>n</b>ow <b>h</b>as <b>i</b>ts <b>o</b>wn <b>buff</b>ered, <b>retry</b>able <b>co</b>py <b>a</b>nd <b>c</b>an <b>proc</b>ess <b>a</b>t <b>i</b>ts <b>o</b>wn <b>spe</b>ed.

**Exam traps**
- "<b>On</b>ly <b>se</b>nd `order_type = premium` <b>mess</b>ages <b>t</b>o <b>th</b>is <b>que</b>ue" → **filter policy** <b>o</b>n <b>t</b>he <b>subscr</b>iption.
- "<b>Consu</b>mers <b>rece</b>ive <b>a</b> JSON <b>enve</b>lope <b>th</b>ey <b>d</b>o <b>n</b>ot <b>wa</b>nt" → **raw message delivery**.
- "<b>O</b>ne <b>eve</b>nt <b>mu</b>st <b>trig</b>ger <b>thr</b>ee <b>indepe</b>ndent <b>workf</b>lows" → **SNS topic → three SQS queues**.

### Amazon EventBridge for developers (skills 1.1.2, 1.1.8) `[also: DOP]`

**What it is.** EventBridge <b>i</b>s <b>a</b> **serverless event bus**: <b>a</b> <b>rou</b>ter <b>th</b>at <b>rece</b>ives **events** (<b>sma</b>ll JSON <b>reco</b>rds <b>say</b>ing "<b>somet</b>hing <b>happ</b>ened", <b>li</b>ke "EC2 <b>inst</b>ance <b>stop</b>ped" <b>o</b>r "<b>ord</b>er <b>pla</b>ced") <b>a</b>nd, <b>bas</b>ed <b>o</b>n **rules** <b>y</b>ou <b>wri</b>te, <b>forw</b>ards <b>ea</b>ch <b>eve</b>nt <b>t</b>o <b>t</b>he <b>rig</b>ht <b>tar</b>get(<b>s</b>). <b>Thi</b>nk <b>o</b>f <b>a</b> <b>ma</b>il <b>sort</b>ing <b>ro</b>om <b>th</b>at <b>rea</b>ds <b>t</b>he <b>addr</b>ess <b>o</b>n <b>eve</b>ry <b>enve</b>lope. <b>I</b>t <b>diff</b>ers <b>fr</b>om SNS <b>beca</b>use <b>rout</b>ing <b>i</b>s **content-based** (<b>rul</b>es <b>insp</b>ect <b>t</b>he <b>eve</b>nt's <b>fie</b>lds) <b>a</b>nd <b>beca</b>use <b>i</b>t <b>nati</b>vely <b>rece</b>ives <b>eve</b>nts <b>fr</b>om AWS <b>serv</b>ices, SaaS <b>part</b>ners <b>a</b>nd <b>yo</b>ur <b>o</b>wn <b>ap</b>ps.

**How it works.**
- **Event structure**: `source` (<b>w</b>ho <b>se</b>nt <b>i</b>t), `detail-type` (<b>wh</b>at <b>ki</b>nd), `detail` (<b>t</b>he <b>payl</b>oad <b>obj</b>ect), `resources`, `time`.
- <b>Produ</b>cers <b>se</b>nd <b>wi</b>th `PutEvents` (<b>u</b>p <b>t</b>o 10 <b>entr</b>ies <b>p</b>er <b>ca</b>ll). <b>T</b>he <b>ca</b>ll <b>c</b>an <b>parti</b>ally <b>fa</b>il: **check `FailedEntryCount` in the response and retry the failed entries**.
- <b>Eve</b>nts <b>g</b>o <b>t</b>o <b>a</b> **bus**: <b>t</b>he <b>defa</b>ult <b>b</b>us (AWS <b>serv</b>ice <b>eve</b>nts), **custom buses** (<b>yo</b>ur <b>ap</b>ps) <b>o</b>r <b>part</b>ner <b>bus</b>es (SaaS <b>provi</b>ders).
- **Rules** <b>ho</b>ld <b>a</b>n **event pattern**: JSON <b>th</b>at <b>mu</b>st <b>mat</b>ch <b>t</b>he <b>eve</b>nt. <b>Matc</b>hing <b>opera</b>tors: <b>exa</b>ct, <b>pre</b>fix, <b>suf</b>fix, <b>nume</b>ric, <b>anyt</b>hing-<b>b</b>ut, <b>exi</b>sts, <b>wild</b>card, <b>a</b>nd `$or`. <b>A</b> <b>ru</b>le <b>h</b>as <b>u</b>p <b>t</b>o **5 targets** (<b>Lam</b>bda, SQS, SNS, <b>St</b>ep <b>Funct</b>ions, API <b>destin</b>ations, <b>a</b>nd <b>ma</b>ny <b>mo</b>re). **Input transformers** <b>resh</b>ape <b>t</b>he <b>eve</b>nt <b>bef</b>ore <b>i</b>t <b>reac</b>hes <b>a</b> <b>tar</b>get.
- **Archive and replay**: <b>sto</b>re <b>eve</b>nts <b>a</b>nd <b>lat</b>er <b>rep</b>lay <b>th</b>em <b>on</b>to <b>a</b> <b>b</b>us (<b>f</b>or <b>exam</b>ple <b>t</b>o <b>repro</b>cess <b>aft</b>er <b>a</b> <b>b</b>ug <b>f</b>ix).
- **Schema registry**: <b>disco</b>vers <b>eve</b>nt <b>sha</b>pes <b>a</b>nd <b>le</b>ts <b>y</b>ou <b>down</b>load <b>typ</b>ed <b>co</b>de <b>bind</b>ings.
- **API destinations**: <b>ca</b>ll <b>a</b>n <b>exte</b>rnal <b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol (HTTP) API <b>a</b>s <b>a</b> <b>tar</b>get, <b>wi</b>th <b>a</b> **connection** <b>th</b>at <b>sto</b>res <b>t</b>he <b>authent</b>ication.
- **EventBridge Pipes**: <b>a</b> <b>poi</b>nt-<b>t</b>o-<b>poi</b>nt <b>pipe</b>line: <b>sou</b>rce (<b>e</b>.<b>g</b>. SQS, DynamoDB <b>str</b>eam) → <b>opti</b>onal <b>fil</b>ter → <b>opti</b>onal **enrichment** (<b>e</b>.<b>g</b>. <b>Lam</b>bda <b>ad</b>ds <b>da</b>ta) → <b>tar</b>get (<b>e</b>.<b>g</b>. <b>St</b>ep <b>Funct</b>ions).
- **EventBridge Scheduler**: <b>o</b>ne-<b>ti</b>me <b>o</b>r <b>recur</b>ring <b>invoca</b>tions <b>o</b>f 270+ <b>tar</b>get <b>typ</b>es (<b>t</b>he <b>mod</b>ern <b>replac</b>ement <b>f</b>or <b>cr</b>on-<b>sty</b>le <b>rul</b>es).

**EventBridge vs SNS.** <b>Cho</b>ose SNS <b>f</b>or <b>sim</b>ple, <b>ve</b>ry <b>hi</b>gh-<b>vol</b>ume <b>f</b>an-<b>o</b>ut <b>wi</b>th <b>attri</b>bute <b>filt</b>ers; <b>cho</b>ose EventBridge <b>wh</b>en <b>y</b>ou <b>ne</b>ed <b>ric</b>her <b>patt</b>ern <b>matc</b>hing, AWS/SaaS <b>eve</b>nts, <b>sched</b>ules, <b>arch</b>ive/<b>rep</b>lay <b>o</b>r <b>ma</b>ny <b>tar</b>get <b>typ</b>es.

**Exam traps**
- "<b>Rou</b>te <b>eve</b>nts <b>b</b>y <b>cont</b>ent <b>t</b>o <b>diffe</b>rent <b>serv</b>ices <b>with</b>out <b>writ</b>ing <b>co</b>de" → **EventBridge rules**.
- "<b>Rea</b>ct <b>t</b>o <b>a</b> <b>Soft</b>ware <b>a</b>s <b>a</b> <b>Serv</b>ice (SaaS) <b>part</b>ner's <b>eve</b>nts" → **partner event bus**.
- "<b>R</b>e-<b>proc</b>ess <b>la</b>st <b>we</b>ek's <b>eve</b>nts <b>aft</b>er <b>a</b> <b>b</b>ug <b>f</b>ix" → **archive + replay**.
- "<b>R</b>un <b>a</b> <b>j</b>ob <b>eve</b>ry <b>nig</b>ht / <b>on</b>ce <b>a</b>t <b>a</b> <b>s</b>et <b>ti</b>me" → **EventBridge Scheduler**.

### AWS Step Functions for developers (skill 1.1.2) `[also: SAA, DOP]`

**What it is.** <b>St</b>ep <b>Funct</b>ions <b>i</b>s <b>a</b> **workflow engine**: <b>y</b>ou <b>dr</b>aw (<b>o</b>r <b>wri</b>te) <b>a</b> <b>flowc</b>hart <b>o</b>f <b>ste</b>ps, <b>a</b>nd AWS <b>ru</b>ns <b>i</b>t, <b>remem</b>bers <b>whe</b>re <b>i</b>t <b>i</b>s, <b>retr</b>ies <b>fail</b>ures <b>a</b>nd <b>reco</b>rds <b>eve</b>ry <b>st</b>ep. <b>I</b>t <b>exi</b>sts <b>beca</b>use <b>chai</b>ning <b>Lam</b>bda <b>funct</b>ions <b>b</b>y <b>ha</b>nd (<b>o</b>ne <b>call</b>ing <b>t</b>he <b>ne</b>xt) <b>i</b>s <b>frag</b>ile: <b>y</b>ou <b>wou</b>ld <b>ha</b>ve <b>t</b>o <b>co</b>de <b>wait</b>ing, <b>retr</b>ies, <b>branc</b>hing <b>a</b>nd <b>sta</b>te <b>your</b>self.

**How it works.**
- <b>Y</b>ou <b>def</b>ine <b>a</b> **state machine** <b>i</b>n <b>Ama</b>zon <b>Sta</b>tes <b>Lang</b>uage (ASL, <b>a</b> JSON <b>for</b>mat; YAML <b>al</b>so <b>wor</b>ks) <b>o</b>r <b>dr</b>aw <b>i</b>t <b>i</b>n **Workflow Studio**. <b>Sta</b>te <b>typ</b>es: **Task** (<b>d</b>o <b>wo</b>rk, <b>e</b>.<b>g</b>. <b>ca</b>ll <b>a</b> <b>Lam</b>bda <b>o</b>r <b>a</b>n AWS API), **Choice** (<b>i</b>f/<b>el</b>se), **Parallel** (<b>r</b>un <b>bran</b>ches <b>a</b>t <b>on</b>ce), **Map** (<b>lo</b>op <b>ov</b>er <b>a</b> <b>li</b>st; **inline** <b>f</b>or <b>sma</b>ll <b>lis</b>ts <b>o</b>r **Distributed** <b>f</b>or <b>mill</b>ions <b>o</b>f <b>ite</b>ms), **Wait**, **Pass**, **Succeed**, **Fail**.
- **Standard vs Express workflows**:
  - **Standard**: <b>ru</b>ns <b>u</b>p <b>t</b>o **1 year**, **exactly-once** <b>execu</b>tion, <b>execu</b>tion <b>hist</b>ory <b>ke</b>pt 90 <b>da</b>ys. <b>F</b>or <b>lo</b>ng, <b>audit</b>able, <b>busi</b>ness <b>proce</b>sses.
  - **Express**: <b>ru</b>ns <b>u</b>p <b>t</b>o **5 minutes**, **at-least-once**, <b>ve</b>ry <b>hi</b>gh <b>vol</b>ume <b>a</b>nd <b>l</b>ow <b>co</b>st; <b>c</b>an <b>b</b>e <b>invo</b>ked <b>synchro</b>nously <b>o</b>r <b>asynchr</b>onously. <b>F</b>or <b>sho</b>rt, <b>hi</b>gh-<b>ra</b>te <b>proce</b>ssing.
- **Error handling is built into the definition**: `Retry` (<b>wi</b>th `ErrorEquals`, `IntervalSeconds`, `MaxAttempts`, `BackoffRate`, `JitterStrategy`) <b>retr</b>ies <b>a</b> <b>fai</b>led <b>st</b>ep <b>wi</b>th <b>grow</b>ing <b>del</b>ays; `Catch` <b>rou</b>tes <b>t</b>o <b>a</b> <b>fall</b>back <b>sta</b>te. <b>Bui</b>lt-<b>i</b>n <b>err</b>or <b>nam</b>es: `States.ALL` (<b>every</b>thing), `States.Timeout`, `States.TaskFailed`.
- **Integration patterns** (<b>h</b>ow <b>a</b> <b>Ta</b>sk <b>wai</b>ts): <b>requ</b>est-<b>resp</b>onse (<b>ca</b>ll <b>a</b>nd <b>mo</b>ve <b>o</b>n), **`.sync`** (<b>wa</b>it <b>unt</b>il <b>t</b>he <b>star</b>ted <b>j</b>ob <b>fini</b>shes, <b>e</b>.<b>g</b>. <b>a</b> <b>bat</b>ch <b>j</b>ob), **`.waitForTaskToken`** (<b>pau</b>se <b>t</b>he <b>work</b>flow <b>unt</b>il <b>somet</b>hing <b>exte</b>rnal <b>cal</b>ls `SendTaskSuccess` <b>o</b>r `SendTaskFailure` <b>wi</b>th <b>t</b>he <b>tok</b>en <b>i</b>t <b>w</b>as <b>giv</b>en: <b>hum</b>an <b>appro</b>vals, <b>thi</b>rd-<b>par</b>ty <b>syst</b>ems). **Direct SDK integrations** <b>ca</b>ll 200+ AWS <b>serv</b>ices <b>stra</b>ight <b>fr</b>om <b>a</b> <b>sta</b>te <b>wi</b>th <b>n</b>o <b>Lam</b>bda "<b>gl</b>ue".
- **Shaping data between states**: **JSONata** (<b>new</b>er, <b>simp</b>ler) <b>o</b>r JSONPath <b>fie</b>lds: `InputPath`, `Parameters`, `ResultSelector`, `ResultPath`, `OutputPath`. <b>Sta</b>te <b>payl</b>oad <b>lim</b>it <b>i</b>s 256 KB, <b>s</b>o <b>pa</b>ss <b>refer</b>ences <b>t</b>o <b>lar</b>ge <b>da</b>ta <b>i</b>n S3.
- **Testing**: <b>t</b>he `TestState` API <b>tes</b>ts <b>o</b>ne <b>sta</b>te <b>i</b>n <b>isola</b>tion; <b>St</b>ep <b>Funct</b>ions <b>Loc</b>al <b>i</b>s <b>t</b>he <b>old</b>er <b>opt</b>ion.

**Exam traps**
- "<b>Coord</b>inate <b>seve</b>ral <b>Lamb</b>das <b>wi</b>th <b>retr</b>ies <b>a</b>nd <b>a</b> <b>man</b>ual <b>appr</b>oval <b>st</b>ep" → **Step Functions** <b>wi</b>th <b>a</b> **task token**.
- "<b>Hi</b>gh-<b>vol</b>ume <b>sho</b>rt <b>workf</b>lows, <b>low</b>est <b>co</b>st" → **Express**. "<b>Ru</b>ns <b>f</b>or <b>da</b>ys/<b>wee</b>ks, <b>mu</b>st <b>b</b>e <b>exac</b>tly <b>on</b>ce" → **Standard**.
- "<b>Wa</b>it <b>f</b>or <b>a</b>n AWS <b>j</b>ob <b>t</b>o <b>fin</b>ish <b>bef</b>ore <b>t</b>he <b>ne</b>xt <b>st</b>ep" → **`.sync`** <b>integr</b>ation.

### Fault tolerance and resilience in code (skill 1.1.3) `[also: DOP]`

**What it is and why.** <b>Clo</b>ud <b>syst</b>ems <b>a</b>re <b>ma</b>de <b>o</b>f <b>ma</b>ny <b>netwo</b>rked <b>par</b>ts, <b>s</b>o **something will fail transiently**: <b>a</b> <b>requ</b>est <b>tim</b>es <b>o</b>ut, <b>a</b> <b>serv</b>ice <b>sa</b>ys "<b>sl</b>ow <b>do</b>wn", <b>a</b> <b>ser</b>ver <b>rest</b>arts. <b>A</b> **fault-tolerant** <b>a</b>pp <b>expe</b>cts <b>th</b>is <b>a</b>nd <b>kee</b>ps <b>work</b>ing <b>o</b>r <b>reco</b>vers <b>b</b>y <b>its</b>elf. <b>T</b>he <b>techn</b>iques <b>bel</b>ow <b>a</b>re <b>t</b>he <b>stan</b>dard <b>tool</b>box.

**Retries with exponential backoff and jitter.** <b>I</b>f <b>a</b> <b>ca</b>ll <b>fai</b>ls, <b>t</b>ry <b>aga</b>in, <b>b</b>ut <b>wa</b>it <b>lon</b>ger <b>ea</b>ch <b>ti</b>me (1 <b>s</b>, 2 <b>s</b>, 4 <b>s</b>, 8 <b>s</b>: **exponential backoff**) <b>a</b>nd <b>a</b>dd <b>a</b> **random** <b>amo</b>unt <b>t</b>o <b>ea</b>ch <b>wa</b>it (**jitter**). <b>T</b>he <b>grow</b>ing <b>wa</b>it <b>giv</b>es <b>t</b>he <b>strug</b>gling <b>serv</b>ice <b>ro</b>om <b>t</b>o <b>reco</b>ver; <b>t</b>he <b>rando</b>mness <b>sto</b>ps <b>thous</b>ands <b>o</b>f <b>clie</b>nts <b>retr</b>ying <b>a</b>t <b>t</b>he <b>sa</b>me <b>inst</b>ant ("<b>thund</b>ering <b>he</b>rd"). <b>T</b>he AWS SDKs <b>d</b>o <b>th</b>is <b>automat</b>ically <b>f</b>or <b>throt</b>tling <b>a</b>nd <b>trans</b>ient <b>err</b>ors. <b>Y</b>ou <b>tu</b>ne `max_attempts` <b>a</b>nd `retry_mode`: `standard` (<b>defa</b>ult) <b>o</b>r `adaptive` (<b>al</b>so <b>appl</b>ies **client-side rate limiting**, <b>slow</b>ing <b>its</b>elf <b>do</b>wn <b>wh</b>en <b>i</b>t <b>se</b>es <b>throt</b>tling).

**Throttling errors** <b>me</b>an "<b>y</b>ou <b>a</b>re <b>send</b>ing <b>t</b>oo <b>mu</b>ch, <b>t</b>oo <b>fa</b>st": `ThrottlingException`, `ProvisionedThroughputExceededException` (DynamoDB), `TooManyRequestsException` (<b>Lam</b>bda, HTTP 429), `SlowDown` (S3, HTTP 503). <b>F</b>ix <b>wi</b>th <b>back</b>off, <b>a</b> <b>low</b>er <b>requ</b>est <b>ra</b>te, <b>batc</b>hing, <b>a</b> <b>quo</b>ta <b>incr</b>ease, <b>o</b>r <b>sprea</b>ding <b>ke</b>ys <b>mo</b>re <b>eve</b>nly.

**Timeouts.** <b>A</b> <b>ca</b>ll <b>with</b>out <b>a</b> <b>time</b>out <b>c</b>an <b>ha</b>ng <b>fore</b>ver <b>a</b>nd <b>t</b>ie <b>u</b>p <b>yo</b>ur <b>thr</b>ead. <b>S</b>et SDK <b>conn</b>ect/<b>re</b>ad <b>time</b>outs **shorter than the caller's own timeout** (<b>f</b>or <b>exam</b>ple <b>a</b> <b>Lam</b>bda <b>beh</b>ind API <b>Gate</b>way <b>mu</b>st <b>fin</b>ish <b>i</b>n <b>und</b>er 29 <b>s</b>, <b>s</b>o <b>i</b>ts <b>downs</b>tream <b>cal</b>ls <b>ne</b>ed <b>shor</b>ter <b>lim</b>its).

**Idempotency.** <b>A</b>n <b>opera</b>tion <b>i</b>s <b>idemp</b>otent <b>i</b>f <b>doi</b>ng <b>i</b>t <b>twi</b>ce <b>h</b>as <b>t</b>he <b>sa</b>me <b>eff</b>ect <b>a</b>s <b>on</b>ce. <b>Retr</b>ies <b>ma</b>ke <b>th</b>is <b>essen</b>tial (<b>a</b> <b>retr</b>ied "<b>cha</b>rge <b>ca</b>rd" <b>mu</b>st <b>n</b>ot <b>cha</b>rge <b>twi</b>ce). <b>Too</b>ls: **idempotency tokens** <b>o</b>n APIs (`ClientToken` <b>i</b>n <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud [EC2] <b>lau</b>nch <b>cal</b>ls, `ClientRequestToken` <b>i</b>n DynamoDB <b>transa</b>ctions <b>a</b>nd <b>St</b>ep <b>Funct</b>ions), **conditional writes** (<b>wri</b>te <b>on</b>ly <b>i</b>f <b>n</b>ot <b>alre</b>ady <b>writ</b>ten), <b>a</b>nd <b>t</b>he <b>Power</b>tools <b>f</b>or AWS <b>Lam</b>bda <b>idempo</b>tency <b>util</b>ity.

**Graceful degradation.** <b>Wh</b>en <b>a</b> <b>n</b>on-<b>crit</b>ical <b>depen</b>dency <b>i</b>s <b>do</b>wn, <b>ser</b>ve <b>a</b> <b>redu</b>ced <b>exper</b>ience <b>inst</b>ead <b>o</b>f <b>a</b>n <b>err</b>or: <b>fa</b>ll <b>ba</b>ck <b>t</b>o <b>cac</b>hed <b>o</b>r <b>sta</b>tic <b>da</b>ta (CloudFront `stale-if-error`, ElastiCache), <b>o</b>r <b>swi</b>tch <b>o</b>ff <b>n</b>on-<b>essen</b>tial <b>feat</b>ures <b>wi</b>th **feature flags** (AWS AppConfig).

**Dead-letter queues and destinations.** <b>Pa</b>rk <b>eve</b>nts <b>th</b>at <b>ke</b>ep <b>fail</b>ing <b>somew</b>here <b>sa</b>fe <b>f</b>or <b>lat</b>er <b>inspe</b>ction <b>a</b>nd <b>reproc</b>essing: SQS DLQ, <b>Lam</b>bda <b>o</b>n-<b>fail</b>ure <b>destin</b>ation, EventBridge <b>tar</b>get DLQ, SNS <b>subscr</b>iption DLQ.

**Bulkheads and limits.** <b>Li</b>ke <b>water</b>tight <b>compar</b>tments <b>i</b>n <b>a</b> <b>sh</b>ip, <b>lim</b>it <b>h</b>ow <b>mu</b>ch <b>o</b>ne <b>compo</b>nent <b>c</b>an <b>cons</b>ume: <b>Lam</b>bda **reserved concurrency** <b>p</b>er <b>func</b>tion, <b>a</b>n SQS <b>que</b>ue <b>t</b>o <b>smo</b>oth <b>lo</b>ad. <b>Ma</b>ny <b>serv</b>ices (<b>Lam</b>bda, DynamoDB, SQS) <b>a</b>re <b>alre</b>ady **multi-AZ** (<b>spr</b>ead <b>ov</b>er <b>seve</b>ral <b>da</b>ta <b>cent</b>ers <b>i</b>n <b>a</b> <b>Reg</b>ion); RDS <b>Pro</b>xy <b>hel</b>ps <b>ap</b>ps <b>surv</b>ive <b>data</b>base <b>fail</b>over.

**Exam traps**
- "<b>Interm</b>ittent `ThrottlingException`" → **exponential backoff with jitter**.
- "<b>Ke</b>ep <b>t</b>he <b>a</b>pp <b>parti</b>ally <b>work</b>ing <b>wh</b>en <b>t</b>he <b>recomme</b>ndation <b>serv</b>ice <b>i</b>s <b>do</b>wn" → **graceful degradation** (<b>fall</b>back/<b>cac</b>hed <b>resp</b>onse).
- "<b>Retr</b>ies <b>cau</b>sed <b>dupli</b>cate <b>ord</b>ers" → **idempotency token / conditional write**.

### Amazon API Gateway: building APIs (skill 1.1.4) `[also: DOP, SAA]`

**What it is.** API <b>Gate</b>way <b>i</b>s <b>a</b> <b>ful</b>ly <b>mana</b>ged **front door for your HTTP APIs**. <b>Clie</b>nts (<b>brow</b>sers, <b>mob</b>ile <b>ap</b>ps, <b>oth</b>er <b>serv</b>ices) <b>ca</b>ll <b>a</b> <b>pub</b>lic URL; API <b>Gate</b>way <b>hand</b>les <b>authent</b>ication, <b>valid</b>ation, <b>throt</b>tling, <b>cach</b>ing <b>a</b>nd <b>th</b>en <b>forw</b>ards <b>t</b>he <b>requ</b>est <b>t</b>o <b>a</b> **backend** (<b>Lam</b>bda, <b>a</b>n HTTP <b>serv</b>ice, <b>o</b>r <b>a</b>n AWS <b>serv</b>ice). <b>Y</b>ou <b>d</b>o <b>n</b>ot <b>r</b>un <b>a</b>ny <b>ser</b>ver <b>f</b>or <b>i</b>t. <b>I</b>t <b>exi</b>sts <b>s</b>o <b>eve</b>ry <b>back</b>end <b>do</b>es <b>n</b>ot <b>ha</b>ve <b>t</b>o <b>r</b>e-<b>imple</b>ment <b>tho</b>se <b>cro</b>ss-<b>cutt</b>ing <b>jo</b>bs.

**The three API types.**
- **REST API**: <b>t</b>he <b>fu</b>ll-<b>feat</b>ured <b>opt</b>ion: <b>requ</b>est <b>valid</b>ation, <b>mapp</b>ing <b>templ</b>ates, <b>usa</b>ge <b>pla</b>ns <b>a</b>nd API <b>ke</b>ys, <b>cach</b>ing, <b>W</b>eb <b>Applic</b>ation <b>Fire</b>wall (WAF) <b>integr</b>ation, <b>reso</b>urce <b>poli</b>cies, <b>priv</b>ate <b>endpo</b>ints, <b>can</b>ary <b>rele</b>ases. (<b>Represen</b>tational <b>Sta</b>te <b>Tran</b>sfer, "REST", <b>i</b>s <b>t</b>he <b>com</b>mon <b>sty</b>le <b>o</b>f URL + HTTP-<b>met</b>hod APIs.)
- **HTTP API**: <b>chea</b>per <b>a</b>nd <b>fas</b>ter <b>wi</b>th <b>a</b> <b>simp</b>ler <b>feat</b>ure <b>s</b>et: JSON <b>W</b>eb <b>Tok</b>en (JWT) <b>author</b>izers, **parameter mapping**, <b>bui</b>lt-<b>i</b>n CORS, <b>b</b>ut <b>n</b>o <b>Velo</b>city <b>Temp</b>late <b>Lang</b>uage (VTL) <b>mapp</b>ing <b>templ</b>ates.
- **WebSocket API**: <b>a</b> **two-way persistent connection** (<b>f</b>or <b>ch</b>at, <b>li</b>ve <b>dashb</b>oards). <b>Rou</b>tes: `$connect`, `$disconnect`, `$default` <b>a</b>nd <b>cus</b>tom <b>rou</b>tes <b>cho</b>sen <b>b</b>y <b>a</b> `routeSelectionExpression`. <b>T</b>he <b>back</b>end <b>pus</b>hes <b>t</b>o <b>a</b> <b>cli</b>ent <b>wi</b>th `POST /@connections/{connectionId}`.

**Endpoint types**: **edge-optimized** (<b>requ</b>ests <b>ent</b>er <b>thro</b>ugh CloudFront <b>ed</b>ge <b>locat</b>ions; <b>be</b>st <b>f</b>or <b>glo</b>bal <b>clie</b>nts), **regional** (<b>clie</b>nts <b>i</b>n <b>t</b>he <b>sa</b>me <b>Reg</b>ion), **private** (<b>reach</b>able <b>on</b>ly <b>fr</b>om <b>ins</b>ide <b>a</b> <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud [VPC] <b>v</b>ia <b>a</b>n <b>inter</b>face <b>endp</b>oint).

**Integrations: what API Gateway does with the request.**
- **Lambda proxy** (`AWS_PROXY`): <b>t</b>he <b>who</b>le <b>requ</b>est <b>i</b>s <b>han</b>ded <b>t</b>o <b>yo</b>ur <b>func</b>tion <b>a</b>s <b>t</b>he `event`. <b>T</b>he <b>func</b>tion <b>mu</b>st <b>ret</b>urn <b>exac</b>tly `{"statusCode": 200, "headers": {...}, "body": "string", "isBase64Encoded": false}`, <b>other</b>wise <b>t</b>he <b>cli</b>ent <b>ge</b>ts **502 Bad Gateway**.
- **Lambda non-proxy (custom)** / **AWS service** (`AWS`): API <b>Gate</b>way <b>its</b>elf <b>trans</b>forms <b>t</b>he <b>requ</b>est <b>a</b>nd <b>resp</b>onse <b>usi</b>ng **mapping templates**. <b>Exam</b>ple: API <b>Gate</b>way → SQS `SendMessage` <b>o</b>r DynamoDB `PutItem` <b>dire</b>ctly, <b>wi</b>th <b>n</b>o <b>Lam</b>bda <b>a</b>t <b>a</b>ll.
- **HTTP proxy / HTTP**: <b>forw</b>ard <b>t</b>o <b>a</b>n HTTP <b>back</b>end; <b>a</b> **VPC Link** <b>reac</b>hes <b>a</b> <b>priv</b>ate <b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer (ALB) <b>o</b>r <b>Netw</b>ork <b>Lo</b>ad <b>Bala</b>ncer (NLB).
- **Mock**: <b>ret</b>urn <b>a</b> <b>can</b>ned <b>resp</b>onse <b>wi</b>th <b>n</b>o <b>back</b>end (<b>proto</b>types, <b>Cro</b>ss-<b>Ori</b>gin <b>Reso</b>urce <b>Shar</b>ing [CORS] <b>prefl</b>ight, <b>cont</b>ract <b>test</b>ing).

**Transforming requests/responses (REST).** **Mapping templates** <b>a</b>re <b>sma</b>ll <b>scri</b>pts <b>i</b>n **VTL** <b>th</b>at <b>resh</b>ape <b>da</b>ta <b>p</b>er <b>cont</b>ent <b>ty</b>pe, <b>usi</b>ng <b>help</b>ers <b>li</b>ke `$input.json('$.field')`, `$input.params('id')`, `$context.requestId`, `$util.escapeJavaScript()`. **Gateway responses** <b>custo</b>mize API <b>Gate</b>way's <b>o</b>wn <b>err</b>or <b>respo</b>nses (<b>f</b>or <b>exam</b>ple <b>a</b>dd CORS <b>head</b>ers <b>t</b>o 4XX/5XX). **Integration response** <b>mapp</b>ing <b>tur</b>ns <b>back</b>end <b>sta</b>tus <b>cod</b>es (<b>matc</b>hed <b>b</b>y <b>reg</b>ex) <b>in</b>to <b>cli</b>ent <b>respo</b>nses. HTTP APIs <b>u</b>se <b>simp</b>ler **parameter mapping** <b>f</b>or <b>head</b>ers, <b>que</b>ry <b>stri</b>ngs <b>a</b>nd <b>pat</b>hs.

**Validation.** <b>A</b> **request validator** <b>che</b>cks <b>t</b>he <b>bo</b>dy <b>agai</b>nst <b>a</b> **model** (<b>a</b> JSON <b>Sch</b>ema <b>descr</b>ibing <b>requ</b>ired <b>fie</b>lds <b>a</b>nd <b>typ</b>es) <b>a</b>nd/<b>o</b>r <b>th</b>at <b>requ</b>ired <b>que</b>ry <b>stri</b>ngs <b>a</b>nd <b>head</b>ers <b>exi</b>st. <b>Inva</b>lid <b>requ</b>ests <b>g</b>et **400** <b>immedi</b>ately <b>a</b>nd **never reach the backend**, <b>sav</b>ing <b>co</b>st. <b>Mod</b>els <b>c</b>an <b>al</b>so <b>gene</b>rate <b>cli</b>ent SDKs.

**CORS.** <b>Brow</b>sers <b>blo</b>ck <b>a</b> <b>pa</b>ge <b>fr</b>om <b>call</b>ing <b>a</b> <b>diffe</b>rent <b>ori</b>gin (<b>dom</b>ain) <b>unl</b>ess <b>t</b>he <b>ser</b>ver <b>repl</b>ies <b>wi</b>th <b>head</b>ers <b>su</b>ch <b>a</b>s `Access-Control-Allow-Origin`. <b>F</b>or <b>n</b>on-<b>sim</b>ple <b>requ</b>ests <b>t</b>he <b>brow</b>ser <b>fir</b>st <b>sen</b>ds <b>a</b>n `OPTIONS` **preflight** <b>requ</b>est. <b>I</b>n REST, "<b>Ena</b>ble CORS" <b>crea</b>tes <b>a</b>n `OPTIONS` <b>mo</b>ck <b>met</b>hod; <b>b</b>ut <b>wi</b>th **proxy integrations your Lambda must itself return the CORS headers**. HTTP APIs <b>ha</b>ve <b>a</b> <b>bui</b>lt-<b>i</b>n CORS <b>sett</b>ing.

**Other features and limits.**
- **Binary media types** <b>f</b>or <b>n</b>on-<b>te</b>xt <b>bod</b>ies; <b>payl</b>oad <b>lim</b>it **10 MB**; <b>integr</b>ation <b>time</b>out **29 s** <b>defa</b>ult (REST <b>regi</b>onal/<b>priv</b>ate <b>c</b>an <b>requ</b>est <b>mo</b>re).
- **Throttling**: <b>acco</b>unt <b>defa</b>ult 10,000 <b>requ</b>ests <b>p</b>er <b>sec</b>ond (<b>r</b>ps) <b>wi</b>th 5,000 <b>bur</b>st; <b>p</b>er-<b>sta</b>ge/<b>met</b>hod <b>lim</b>its; **usage plans** <b>met</b>er <b>a</b>nd <b>lim</b>it <b>ea</b>ch API <b>k</b>ey.
- **Caching** (REST): <b>a</b> <b>sta</b>ge <b>cac</b>he <b>o</b>f 0.5–237 GB, TTL <b>defa</b>ult 300 <b>s</b> (<b>m</b>ax 3,600), <b>config</b>urable <b>p</b>er <b>met</b>hod. <b>Clie</b>nts <b>c</b>an <b>byp</b>ass <b>i</b>t <b>wi</b>th `Cache-Control: max-age=0` <b>on</b>ly <b>i</b>f <b>autho</b>rized.
- **Custom domain names** <b>wi</b>th <b>ba</b>se <b>pa</b>th <b>mapp</b>ings; **OpenAPI** <b>imp</b>ort/<b>exp</b>ort; **SDK generation**.

**Exam traps**
- "<b>Rej</b>ect <b>requ</b>ests <b>miss</b>ing <b>requ</b>ired <b>fie</b>lds <b>bef</b>ore <b>Lam</b>bda <b>ru</b>ns" → **request validator + model**.
- "<b>Trans</b>form <b>a</b> <b>leg</b>acy XML <b>back</b>end <b>resp</b>onse <b>t</b>o JSON" → **mapping template**.
- "<b>Brow</b>ser <b>ge</b>ts <b>a</b> CORS <b>err</b>or <b>wi</b>th <b>Lam</b>bda <b>pro</b>xy" → **return CORS headers from the Lambda** (<b>a</b>nd <b>han</b>dle OPTIONS).
- "<b>Wri</b>te <b>t</b>o SQS <b>with</b>out <b>Lam</b>bda" → **AWS service integration**.
- "502 <b>fr</b>om API <b>Gate</b>way" → <b>Lam</b>bda <b>resp</b>onse <b>n</b>ot <b>i</b>n <b>pro</b>xy <b>for</b>mat.
- "<b>Chea</b>pest, <b>simp</b>lest API <b>wi</b>th JWT <b>au</b>th" → **HTTP API**.

### Calling AWS services with APIs and SDKs (skill 1.1.5) `[also: DOP]`

**What it is.** <b>Eve</b>ry AWS <b>serv</b>ice <b>i</b>s <b>contr</b>olled <b>thro</b>ugh <b>a</b> <b>w</b>eb API (<b>sig</b>ned HTTPS <b>requ</b>ests). <b>Nob</b>ody <b>wri</b>tes <b>tho</b>se <b>b</b>y <b>ha</b>nd: <b>t</b>he **Software Development Kit (SDK)** <b>f</b>or <b>yo</b>ur <b>lang</b>uage (`boto3` <b>f</b>or <b>Pyt</b>hon, AWS SDK <b>f</b>or JavaScript v3, <b>e</b>tc.) <b>wra</b>ps <b>ea</b>ch API <b>i</b>n <b>nor</b>mal <b>func</b>tion <b>cal</b>ls <b>a</b>nd <b>hand</b>les <b>requ</b>est <b>sign</b>ing, <b>retr</b>ies <b>a</b>nd <b>err</b>ors. <b>T</b>he **AWS Command Line Interface (CLI)** <b>i</b>s <b>t</b>he <b>sa</b>me <b>id</b>ea <b>f</b>or <b>t</b>he <b>term</b>inal.

**How the SDK finds credentials (the credential provider chain).** <b>Yo</b>ur <b>co</b>de <b>sho</b>uld <b>nev</b>er <b>cont</b>ain <b>acc</b>ess <b>ke</b>ys. <b>T</b>he SDK <b>loo</b>ks <b>i</b>n <b>a</b> <b>fix</b>ed <b>ord</b>er <b>a</b>nd <b>us</b>es <b>t</b>he <b>fir</b>st <b>i</b>t <b>fin</b>ds:
1. <b>Expl</b>icit <b>creden</b>tials <b>i</b>n <b>co</b>de (<b>avo</b>id).
2. **Environment variables**: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`.
3. **Web identity token** (<b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice [EKS] IAM <b>Rol</b>es <b>f</b>or <b>Serv</b>ice <b>Acco</b>unts [IRSA] <b>usi</b>ng OpenID <b>Conn</b>ect [OIDC]).
4. <b>Sha</b>red **config/credentials files** (`~/.aws`): <b>prof</b>iles, **Identity and Access Management (IAM) Identity Center / Single Sign-On (SSO)** <b>prof</b>iles, `credential_process`.
5. **Container credentials** (<b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice [ECS] <b>ta</b>sk <b>ro</b>le <b>endp</b>oint, EKS <b>P</b>od <b>Iden</b>tity).
6. **EC2 instance metadata (IMDSv2)** <b>ro</b>le <b>creden</b>tials.

<b>I</b>n **Lambda**, <b>creden</b>tials <b>co</b>me <b>fr</b>om <b>t</b>he <b>func</b>tion's **execution role** <b>v</b>ia <b>enviro</b>nment <b>varia</b>bles. <b>T</b>he **Region** <b>com</b>es <b>fr</b>om <b>cli</b>ent <b>con</b>fig, `AWS_REGION`/`AWS_DEFAULT_REGION`, <b>o</b>r <b>t</b>he <b>prof</b>ile.

**SDK features worth knowing.**
- **Clients** (<b>l</b>ow-<b>lev</b>el, <b>o</b>ne <b>met</b>hod <b>p</b>er API <b>ca</b>ll) <b>v</b>s **resources / document clients** (<b>hig</b>her <b>lev</b>el; <b>e</b>.<b>g</b>. DynamoDB `DocumentClient`/`Table` <b>conv</b>erts <b>nat</b>ive <b>typ</b>es <b>f</b>or <b>y</b>ou).
- **Paginators**: <b>mo</b>st <b>li</b>st <b>cal</b>ls <b>ret</b>urn <b>o</b>ne <b>pa</b>ge (<b>e</b>.<b>g</b>. 1,000 S3 <b>obje</b>cts); <b>a</b> <b>pagin</b>ator <b>loo</b>ps <b>thro</b>ugh <b>t</b>he <b>pag</b>es <b>f</b>or <b>y</b>ou.
- **Waiters**: <b>po</b>ll <b>unt</b>il <b>a</b> <b>sta</b>te <b>i</b>s <b>reac</b>hed (`bucket_exists`, `instance_running`).
- **Retries/backoff** (<b>s</b>ee <b>abo</b>ve) <b>a</b>nd **error handling**: <b>serv</b>ice <b>err</b>or <b>cod</b>es <b>su</b>ch <b>a</b>s `ConditionalCheckFailedException`, `NoSuchKey`, `AccessDenied`, <b>pl</b>us <b>t</b>he HTTP <b>sta</b>tus <b>a</b>nd <b>a</b> **request ID** <b>t</b>o <b>quo</b>te <b>t</b>o AWS <b>supp</b>ort.
- **Presigners**: <b>gene</b>rate <b>ti</b>me-<b>limi</b>ted URLs (S3/CloudFront) <b>th</b>at <b>l</b>et <b>some</b>one <b>with</b>out <b>creden</b>tials <b>upl</b>oad <b>o</b>r <b>down</b>load <b>o</b>ne <b>obj</b>ect.
- **Endpoint configuration**: VPC <b>endpo</b>ints, <b>Fede</b>ral <b>Inform</b>ation <b>Proce</b>ssing <b>Stand</b>ards (FIPS), <b>du</b>al-<b>sta</b>ck. **S3 Transfer Manager** <b>do</b>es <b>multi</b>part, <b>para</b>llel <b>uplo</b>ads.
- **Initialize clients outside the Lambda handler** <b>s</b>o <b>connec</b>tions <b>a</b>re <b>reu</b>sed <b>acr</b>oss <b>invoca</b>tions.

**AWS CLI.** <b>Prof</b>iles (`--profile`), `--query` (<b>fil</b>ter <b>out</b>put <b>wi</b>th JSON <b>Matc</b>hing <b>Expre</b>ssion <b>Pa</b>th, JMESPath), `--output json|table|text`, `--dry-run` (EC2: <b>che</b>ck <b>permi</b>ssion <b>with</b>out <b>act</b>ing), `--debug`, <b>pagin</b>ation <b>fla</b>gs, `aws configure sso` <b>f</b>or SSO <b>log</b>in. **AWS CloudShell** <b>i</b>s <b>a</b> <b>brow</b>ser-<b>bas</b>ed <b>she</b>ll <b>wi</b>th <b>t</b>he CLI <b>preins</b>talled <b>th</b>at <b>us</b>es <b>yo</b>ur <b>cons</b>ole <b>creden</b>tials, <b>wi</b>th <b>a</b> <b>persi</b>stent 1 GB <b>ho</b>me <b>direc</b>tory <b>p</b>er <b>Reg</b>ion; <b>i</b>t <b>c</b>an <b>r</b>un <b>ins</b>ide <b>a</b> VPC.

**Exam traps**
- "<b>A</b>pp <b>o</b>n EC2 <b>sho</b>uld <b>n</b>ot <b>sto</b>re <b>acc</b>ess <b>ke</b>ys" → **instance profile role** (<b>t</b>he SDK <b>pic</b>ks <b>i</b>t <b>u</b>p <b>automat</b>ically).
- "<b>Loc</b>al <b>d</b>ev <b>wi</b>th SSO <b>creden</b>tials" → `aws configure sso` <b>prof</b>ile.
- "<b>Wa</b>it <b>unt</b>il <b>a</b> <b>reso</b>urce <b>i</b>s <b>rea</b>dy" → **waiter**.
- "<b>Li</b>st <b>mo</b>re <b>th</b>an 1,000 S3 <b>obje</b>cts" → **paginator**.
- "<b>Ha</b>rd-<b>cod</b>ed <b>ke</b>ys <b>fou</b>nd <b>i</b>n <b>co</b>de" → <b>rem</b>ove; <b>u</b>se <b>rol</b>es.

### Managing streaming data (skill 1.1.6) `[also: DEA, SAA]`

**What streaming data is.** <b>A</b> **stream** <b>i</b>s <b>a</b>n <b>endl</b>ess, <b>orde</b>red <b>fl</b>ow <b>o</b>f <b>sma</b>ll <b>reco</b>rds (<b>cli</b>cks, <b>sen</b>sor <b>read</b>ings, <b>l</b>og <b>lin</b>es) <b>th</b>at <b>y</b>ou <b>proc</b>ess <b>contin</b>uously <b>a</b>s <b>i</b>t <b>arri</b>ves, <b>rat</b>her <b>th</b>an <b>i</b>n <b>nigh</b>tly <b>batc</b>hes. <b>Unl</b>ike <b>a</b> <b>que</b>ue, <b>a</b> <b>str</b>eam **keeps** <b>reco</b>rds <b>f</b>or <b>a</b> <b>reten</b>tion <b>per</b>iod <b>s</b>o <b>ma</b>ny <b>read</b>ers <b>c</b>an <b>re</b>ad <b>th</b>em <b>a</b>nd <b>y</b>ou <b>c</b>an <b>r</b>e-<b>re</b>ad ("<b>rep</b>lay").

**Kinesis Data Streams (KDS): a durable, replayable log.**
- <b>A</b> <b>str</b>eam <b>i</b>s <b>spl</b>it <b>in</b>to **shards**. <b>Ea</b>ch <b>sha</b>rd <b>acce</b>pts **1 MB/s or 1,000 records/s in** <b>a</b>nd <b>ser</b>ves **2 MB/s out** (<b>sha</b>red <b>b</b>y <b>a</b>ll <b>stan</b>dard <b>consu</b>mers, <b>wi</b>th <b>a</b> <b>lim</b>it <b>o</b>f **5 `GetRecords` calls/s per shard**). <b>Mo</b>re <b>sha</b>rds = <b>mo</b>re <b>throu</b>ghput. **On-demand capacity mode** <b>le</b>ts AWS <b>a</b>dd <b>sha</b>rds <b>automat</b>ically; **provisioned** <b>mo</b>de <b>mak</b>es <b>y</b>ou <b>cho</b>ose <b>a</b>nd **reshard** (<b>spl</b>it/<b>mer</b>ge) <b>your</b>self.
- **Producers** <b>wri</b>te <b>wi</b>th `PutRecord` <b>o</b>r `PutRecords` (<b>u</b>p <b>t</b>o 500 <b>reco</b>rds <b>a</b>nd 5 MB <b>p</b>er <b>ca</b>ll). <b>Ea</b>ch <b>rec</b>ord <b>h</b>as <b>a</b> **partition key**: <b>Kine</b>sis <b>has</b>hes <b>i</b>t <b>t</b>o <b>pi</b>ck <b>t</b>he <b>sha</b>rd, <b>s</b>o <b>reco</b>rds <b>wi</b>th <b>t</b>he <b>sa</b>me <b>k</b>ey <b>st</b>ay **in order** <b>i</b>n <b>t</b>he <b>sa</b>me <b>sha</b>rd. <b>A</b> **high-cardinality** <b>k</b>ey (<b>ma</b>ny <b>dist</b>inct <b>val</b>ues, <b>li</b>ke userId) <b>spre</b>ads <b>lo</b>ad <b>eve</b>nly; <b>a</b> <b>l</b>ow-<b>cardin</b>ality <b>k</b>ey <b>crea</b>tes <b>a</b> **hot shard**. <b>Ea</b>ch <b>rec</b>ord <b>ge</b>ts <b>a</b> **sequence number**. `PutRecords` <b>c</b>an **partially fail**: <b>che</b>ck `FailedRecordCount` <b>a</b>nd <b>ret</b>ry <b>on</b>ly <b>t</b>he <b>fai</b>led <b>on</b>es. <b>T</b>he **Kinesis Producer Library (KPL)** <b>ad</b>ds <b>batc</b>hing, <b>aggreg</b>ation <b>a</b>nd <b>retr</b>ies (<b>asynch</b>ronous); <b>t</b>he <b>Kine</b>sis <b>Age</b>nt <b>shi</b>ps <b>l</b>og <b>fil</b>es.
- **Consumers** <b>re</b>ad <b>fr</b>om <b>a</b> <b>posi</b>tion <b>th</b>ey <b>tra</b>ck. <b>T</b>he **Kinesis Client Library (KCL)** <b>coordi</b>nates <b>work</b>ers: <b>o</b>ne <b>wor</b>ker <b>p</b>er <b>sha</b>rd "<b>lea</b>se", <b>wi</b>th **checkpoints stored in a DynamoDB table**. <b>A</b> **Lambda event source mapping (ESM)** <b>i</b>s <b>t</b>he <b>simp</b>lest <b>cons</b>umer: <b>Lam</b>bda <b>pol</b>ls <b>t</b>he <b>str</b>eam <b>f</b>or <b>y</b>ou <b>a</b>nd <b>invo</b>kes <b>yo</b>ur <b>func</b>tion <b>wi</b>th <b>batc</b>hes. <b>I</b>ts <b>sett</b>ings: <b>bat</b>ch <b>si</b>ze, **batching window**, **parallelization factor** (<b>u</b>p <b>t</b>o 10 <b>concu</b>rrent <b>batc</b>hes <b>p</b>er <b>sha</b>rd), <b>star</b>ting <b>posi</b>tion (`TRIM_HORIZON` = <b>old</b>est, `LATEST`, `AT_TIMESTAMP`), **bisect batch on error**, <b>m</b>ax <b>retr</b>ies, <b>m</b>ax <b>rec</b>ord <b>a</b>ge, <b>o</b>n-<b>fail</b>ure <b>destin</b>ation, <b>a</b>nd **tumbling windows** (<b>aggre</b>gate <b>ov</b>er <b>fix</b>ed <b>ti</b>me <b>wind</b>ows). <b>Reco</b>rds <b>arr</b>ive **base64-encoded** <b>i</b>n <b>t</b>he <b>Lam</b>bda <b>eve</b>nt.
- **Enhanced fan-out (EFO)**: <b>norm</b>ally <b>a</b>ll <b>consu</b>mers <b>sha</b>re <b>a</b> <b>sha</b>rd's 2 MB/<b>s</b>. <b>Wi</b>th EFO <b>ea</b>ch <b>regis</b>tered <b>cons</b>umer <b>ge</b>ts <b>i</b>ts **own dedicated 2 MB/s per shard**, <b>pus</b>hed <b>t</b>o <b>i</b>t <b>v</b>ia `SubscribeToShard` (<b>low</b>er <b>late</b>ncy; <b>u</b>p <b>t</b>o 20 <b>consu</b>mers).
- **Retention**: 24 <b>h</b> <b>defa</b>ult, <b>u</b>p <b>t</b>o 365 <b>da</b>ys.
- **Problems**: `ProvisionedThroughputExceededException` → <b>mo</b>re <b>sha</b>rds/<b>o</b>n-<b>dem</b>and, <b>a</b> <b>bet</b>ter <b>parti</b>tion <b>k</b>ey, <b>back</b>off. <b>A</b> <b>cons</b>umer <b>fall</b>ing <b>beh</b>ind <b>sho</b>ws <b>a</b>s <b>hi</b>gh `IteratorAgeMilliseconds` → <b>mo</b>re <b>sha</b>rds, <b>hig</b>her <b>parallel</b>ization <b>fac</b>tor, <b>o</b>r EFO.

**Amazon Data Firehose: a managed delivery truck.** <b>Y</b>ou <b>d</b>o <b>n</b>ot <b>man</b>age <b>sha</b>rds <b>o</b>r <b>consu</b>mers; <b>y</b>ou <b>pi</b>ck <b>a</b> <b>sou</b>rce <b>a</b>nd <b>a</b> <b>destin</b>ation (S3, <b>Reds</b>hift, OpenSearch, <b>Spl</b>unk, HTTP <b>endpo</b>ints, <b>Apa</b>che <b>Iceb</b>erg <b>tab</b>les). <b>I</b>t **buffers** <b>reco</b>rds <b>unt</b>il <b>a</b> <b>si</b>ze <b>o</b>r <b>ti</b>me <b>thres</b>hold <b>i</b>s <b>h</b>it, <b>th</b>en <b>deli</b>vers <b>a</b> <b>bat</b>ch (<b>s</b>o "<b>ne</b>ar <b>re</b>al-<b>ti</b>me", <b>n</b>ot <b>inst</b>ant). <b>O</b>n <b>t</b>he <b>w</b>ay <b>i</b>t <b>c</b>an <b>r</b>un <b>a</b> **Lambda transformation** (<b>yo</b>ur <b>func</b>tion <b>retu</b>rns <b>ea</b>ch <b>rec</b>ord <b>wi</b>th <b>i</b>ts `recordId`, <b>a</b> `result` <b>o</b>f `Ok`, `Dropped` <b>o</b>r `ProcessingFailed`, <b>a</b>nd base64 `data`), **convert JSON to Parquet/ORC** (<b>colu</b>mnar <b>form</b>ats <b>th</b>at <b>ma</b>ke <b>analy</b>tics <b>quer</b>ies <b>chea</b>per) <b>a</b>nd **dynamically partition** S3 <b>out</b>put. <b>Produ</b>cers <b>u</b>se `PutRecord`/`PutRecordBatch` (500 <b>reco</b>rds).

**DynamoDB Streams.** <b>A</b>n <b>orde</b>red, <b>it</b>em-<b>lev</b>el **change log** <b>o</b>f <b>a</b> DynamoDB <b>tab</b>le, <b>ke</b>pt <b>f</b>or 24 <b>h</b>. <b>A</b> <b>Lam</b>bda ESM <b>c</b>an <b>rea</b>ct <b>t</b>o <b>ea</b>ch <b>cha</b>nge. <b>T</b>he **stream view type** <b>deci</b>des <b>wh</b>at <b>ea</b>ch <b>rec</b>ord <b>hol</b>ds: `KEYS_ONLY`, `NEW_IMAGE`, `OLD_IMAGE`, <b>o</b>r `NEW_AND_OLD_IMAGES`. <b>Us</b>es: <b>trig</b>gers, <b>replic</b>ation, <b>aggreg</b>ation, <b>aud</b>it. <b>F</b>or <b>lon</b>ger <b>reten</b>tion <b>o</b>r <b>mo</b>re <b>consu</b>mers <b>u</b>se **Kinesis Data Streams for DynamoDB**.

**Related services.** **Amazon OpenSearch Service** <b>i</b>s <b>a</b> <b>sea</b>rch/<b>l</b>og-<b>analy</b>tics <b>eng</b>ine, <b>f</b>ed <b>v</b>ia <b>Fire</b>hose <b>o</b>r OpenSearch <b>Inges</b>tion. **Amazon Athena** <b>ru</b>ns <b>Struc</b>tured <b>Que</b>ry <b>Lang</b>uage (SQL) <b>dire</b>ctly <b>ov</b>er <b>fil</b>es <b>i</b>n S3 <b>a</b>nd <b>char</b>ges <b>p</b>er <b>da</b>ta <b>scan</b>ned.

**Choosing.**

| <b>Ne</b>ed | <b>Pi</b>ck |
|---|---|
| <b>Re</b>al-<b>ti</b>me, <b>orde</b>red <b>p</b>er <b>k</b>ey, <b>mult</b>iple <b>consu</b>mers, <b>rep</b>lay | **Kinesis Data Streams** |
| <b>La</b>nd <b>da</b>ta <b>i</b>n S3/<b>Reds</b>hift/OpenSearch <b>wi</b>th <b>lea</b>st <b>co</b>de, <b>min</b>ute-<b>lev</b>el <b>del</b>ay OK | **Firehose** |
| <b>Rea</b>ct <b>t</b>o DynamoDB <b>it</b>em <b>chan</b>ges | **DynamoDB Streams + Lambda** |

**Exam traps**
- "<b>Orde</b>red <b>proce</b>ssing <b>p</b>er <b>cust</b>omer <b>i</b>n <b>re</b>al <b>ti</b>me <b>wi</b>th <b>mult</b>iple <b>consu</b>mers <b>a</b>nd <b>rep</b>lay" → **KDS with customerId partition key**.
- "<b>Deli</b>ver <b>clicks</b>tream <b>t</b>o S3 <b>i</b>n <b>batc</b>hes <b>wi</b>th <b>lea</b>st <b>co</b>de" → **Firehose**.
- "<b>Rea</b>ct <b>t</b>o DynamoDB <b>it</b>em <b>chan</b>ges" → **DynamoDB Streams + Lambda**.
- "<b>Cons</b>umer <b>fall</b>ing <b>beh</b>ind" → `IteratorAge` → <b>mo</b>re <b>sha</b>rds / <b>parallel</b>ization <b>fac</b>tor / EFO.

### Serialization and deserialization (skill 1.1.7)

**What it is.** **Serialization** <b>tur</b>ns <b>a</b>n <b>i</b>n-<b>mem</b>ory <b>obj</b>ect <b>in</b>to <b>te</b>xt <b>o</b>r <b>byt</b>es <b>th</b>at <b>c</b>an <b>b</b>e <b>se</b>nt <b>o</b>r <b>sto</b>red; **deserialization** <b>tur</b>ns <b>i</b>t <b>ba</b>ck. <b>Diffe</b>rent AWS <b>serv</b>ices <b>exp</b>ect <b>diffe</b>rent <b>form</b>ats, <b>a</b>nd <b>ma</b>ny <b>ex</b>am <b>bu</b>gs <b>a</b>re <b>ju</b>st "<b>t</b>he <b>da</b>ta <b>w</b>as <b>i</b>n <b>t</b>he <b>wro</b>ng <b>sha</b>pe".

- **JSON everywhere.** <b>Lam</b>bda <b>eve</b>nts <b>a</b>re JSON. <b>Wi</b>th API <b>Gate</b>way <b>pro</b>xy <b>integr</b>ation, `event["body"]` <b>i</b>s <b>a</b> **string**, <b>s</b>o <b>par</b>se <b>i</b>t (`json.loads(event["body"])`), <b>a</b>nd <b>yo</b>ur <b>resp</b>onse `body` <b>mu</b>st <b>al</b>so <b>b</b>e <b>a</b> **string** (`json.dumps(...)`). <b>A</b>n SQS <b>mess</b>age `Body` <b>i</b>s <b>a</b> <b>str</b>ing; <b>i</b>f <b>i</b>t <b>ca</b>me <b>thro</b>ugh SNS <b>i</b>t <b>cont</b>ains <b>a</b>n <b>inn</b>er JSON `Message` <b>unl</b>ess <b>r</b>aw <b>deli</b>very <b>i</b>s <b>o</b>n. EventBridge `detail` <b>i</b>s <b>a</b>n <b>obj</b>ect. <b>St</b>ep <b>Funct</b>ions <b>pas</b>ses JSON <b>betw</b>een <b>sta</b>tes (<b>lim</b>it 256 KB, <b>s</b>o <b>sto</b>re <b>lar</b>ge <b>da</b>ta <b>i</b>n S3 <b>a</b>nd <b>pa</b>ss <b>a</b> <b>refer</b>ence).
- **Base64** <b>i</b>s <b>a</b> <b>w</b>ay <b>t</b>o <b>wri</b>te <b>bin</b>ary <b>byt</b>es <b>a</b>s <b>pla</b>in <b>te</b>xt. <b>I</b>t <b>sho</b>ws <b>u</b>p <b>i</b>n <b>Kine</b>sis `data` <b>i</b>n <b>Lam</b>bda <b>eve</b>nts, <b>Fire</b>hose <b>transfo</b>rmation <b>reco</b>rds, API <b>Gate</b>way <b>bin</b>ary <b>bod</b>ies (`isBase64Encoded`), <b>a</b>nd <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice (KMS) `Encrypt` <b>out</b>put (`CiphertextBlob` <b>byt</b>es, base64 <b>i</b>n <b>t</b>he CLI).
- **DynamoDB typed JSON** (<b>l</b>ow-<b>lev</b>el API) <b>lab</b>els <b>eve</b>ry <b>val</b>ue <b>wi</b>th <b>i</b>ts <b>ty</b>pe: `{"S": "a"}` <b>str</b>ing, `{"N": "1"}` <b>num</b>ber (<b>se</b>nt **as a string**), `{"BOOL": true}`, `{"M": {...}}` <b>m</b>ap, `{"L": [...]}` <b>li</b>st, `{"SS": [...]}` <b>str</b>ing <b>s</b>et, `{"B": ...}` <b>bin</b>ary. **Document clients** (`boto3.resource('dynamodb').Table`, `DynamoDBDocumentClient` <b>i</b>n JS v3) **marshall/unmarshall** <b>nat</b>ive <b>typ</b>es <b>f</b>or <b>y</b>ou (<b>Pyt</b>hon <b>retu</b>rns <b>numb</b>ers <b>a</b>s `Decimal`). DynamoDB <b>Stre</b>ams <b>reco</b>rds <b>arr</b>ive <b>i</b>n <b>typ</b>ed JSON.
- **Dates and numbers**: <b>u</b>se ISO 8601 <b>stri</b>ngs <b>o</b>r <b>epo</b>ch <b>seco</b>nds. DynamoDB **TTL requires an epoch-seconds Number**.
- **Schemas** <b>desc</b>ribe <b>da</b>ta <b>sha</b>pe: EventBridge <b>sch</b>ema <b>regi</b>stry <b>co</b>de <b>bind</b>ings, <b>Av</b>ro/<b>Prot</b>obuf <b>wi</b>th <b>sch</b>ema <b>regis</b>tries <b>f</b>or <b>Kaf</b>ka, JSON <b>Sch</b>ema <b>mod</b>els <b>i</b>n API <b>Gate</b>way.

**Exam traps**
- "<b>Lam</b>bda <b>beh</b>ind API <b>Gate</b>way <b>fai</b>ls <b>pars</b>ing <b>inp</b>ut" → `event.body` <b>i</b>s <b>a</b> **JSON string**.
- "TTL <b>n</b>ot <b>dele</b>ting <b>ite</b>ms" → <b>attri</b>bute <b>i</b>s <b>n</b>ot <b>a</b>n **epoch seconds Number**.
- "<b>Kine</b>sis <b>da</b>ta <b>unrea</b>dable <b>i</b>n <b>Lam</b>bda" → **base64 decode** <b>i</b>t.

### Event-driven patterns (skill 1.1.8) `[also: DOP]`

**What it is.** <b>I</b>n <b>a</b>n **event-driven** <b>des</b>ign, <b>compo</b>nents <b>anno</b>unce <b>fac</b>ts ("<b>a</b>n <b>ima</b>ge <b>w</b>as <b>uplo</b>aded") <b>a</b>nd <b>oth</b>er <b>compo</b>nents <b>rea</b>ct, <b>inst</b>ead <b>o</b>f <b>bei</b>ng <b>cal</b>led <b>dire</b>ctly. <b>T</b>he <b>prod</b>ucer <b>do</b>es <b>n</b>ot <b>kn</b>ow <b>o</b>r <b>ca</b>re <b>w</b>ho <b>list</b>ens.

- **S3 Event Notifications**: S3 <b>emi</b>ts <b>eve</b>nts <b>f</b>or <b>obj</b>ect <b>crea</b>ted/<b>remo</b>ved/<b>rest</b>ored/<b>replic</b>ation/<b>lifec</b>ycle/<b>tagg</b>ing, <b>filt</b>ered <b>b</b>y <b>k</b>ey **prefix/suffix**, <b>t</b>o **Lambda, SQS (standard) or SNS**. <b>O</b>r <b>ena</b>ble **EventBridge** <b>deli</b>very <b>f</b>or <b>adva</b>nced <b>filt</b>ers, <b>mult</b>iple <b>targ</b>ets <b>a</b>nd <b>arch</b>ive/<b>rep</b>lay. <b>T</b>he <b>destin</b>ation <b>nee</b>ds <b>a</b> **resource policy** <b>th</b>at <b>all</b>ows `s3.amazonaws.com`. <b>Rul</b>es <b>f</b>or <b>t</b>he <b>sa</b>me <b>eve</b>nt <b>ty</b>pe <b>mu</b>st <b>n</b>ot <b>ha</b>ve **overlapping filters**. <b>Avo</b>id **recursion**: <b>i</b>f <b>yo</b>ur <b>func</b>tion <b>wri</b>tes <b>i</b>ts <b>out</b>put <b>ba</b>ck <b>in</b>to <b>t</b>he <b>pre</b>fix <b>th</b>at <b>trig</b>gers <b>i</b>t, <b>y</b>ou <b>cre</b>ate <b>a</b>n <b>infi</b>nite <b>lo</b>op; <b>wri</b>te <b>t</b>o <b>a</b> <b>diffe</b>rent <b>buc</b>ket/<b>pre</b>fix. <b>Deli</b>very <b>i</b>s <b>usua</b>lly <b>seco</b>nds <b>a</b>nd <b>a</b>t <b>lea</b>st <b>on</b>ce, <b>a</b>nd <b>t</b>he <b>obj</b>ect <b>k</b>ey <b>i</b>n <b>t</b>he <b>eve</b>nt <b>i</b>s **URL-encoded** (<b>dec</b>ode `+` <b>a</b>nd `%xx`).
- **SQS-driven**: <b>produ</b>cers <b>enqu</b>eue; <b>a</b> <b>Lam</b>bda ESM <b>cons</b>umes <b>i</b>n <b>batc</b>hes.
- **SNS fan-out** <b>t</b>o SQS <b>que</b>ues/<b>Lamb</b>das <b>wi</b>th <b>fil</b>ter <b>poli</b>cies.
- **EventBridge** <b>f</b>or <b>cont</b>ent <b>rout</b>ing <b>a</b>nd <b>sched</b>uled <b>eve</b>nts.
- **DynamoDB Streams / Kinesis** <b>f</b>or <b>cha</b>nge-<b>da</b>ta <b>a</b>nd <b>str</b>eam <b>proce</b>ssing.
- **Transactional outbox**: <b>t</b>o <b>avo</b>id "<b>sav</b>ed <b>t</b>he <b>ord</b>er <b>b</b>ut <b>lo</b>st <b>t</b>he <b>eve</b>nt" (<b>o</b>r <b>t</b>he <b>reve</b>rse), <b>wri</b>te <b>t</b>he <b>busi</b>ness <b>da</b>ta **and** <b>a</b>n <b>eve</b>nt <b>rec</b>ord <b>i</b>n <b>o</b>ne DynamoDB <b>transa</b>ction, <b>a</b>nd <b>l</b>et <b>a</b> <b>str</b>eam <b>publ</b>ish <b>t</b>he <b>eve</b>nt.

**Exam traps**
- "<b>Gene</b>rate <b>thumb</b>nails <b>wh</b>en <b>ima</b>ges <b>a</b>re <b>uplo</b>aded" → **S3 event → Lambda** (<b>wri</b>te <b>t</b>o <b>anot</b>her <b>buc</b>ket/<b>pre</b>fix).
- "<b>Seve</b>ral <b>serv</b>ices <b>mu</b>st <b>rea</b>ct <b>t</b>o <b>uplo</b>ads <b>wi</b>th <b>diffe</b>rent <b>filt</b>ers" → **S3 → EventBridge**.
- "<b>Func</b>tion <b>trig</b>gers <b>its</b>elf <b>endle</b>ssly" → <b>out</b>put <b>writ</b>ten <b>t</b>o <b>t</b>he <b>trig</b>ger <b>pre</b>fix.

### AI-assisted development tools (skill 1.1.9)

**What it is.** AI <b>cod</b>ing <b>assis</b>tants <b>he</b>lp <b>y</b>ou <b>wri</b>te, <b>rev</b>iew <b>a</b>nd <b>main</b>tain <b>co</b>de. <b>T</b>he <b>ex</b>am <b>tes</b>ts <b>t</b>he <b>vocab</b>ulary <b>o</b>f <b>wh</b>at <b>th</b>ey <b>d</b>o <b>a</b>nd AWS's <b>to</b>ol, **Kiro**.

**Kiro** <b>i</b>s AWS's **agentic** (<b>i</b>t <b>pla</b>ns <b>a</b>nd <b>perf</b>orms <b>mul</b>ti-<b>st</b>ep <b>wo</b>rk) <b>develo</b>pment <b>enviro</b>nment, <b>avail</b>able <b>a</b>s <b>a</b>n <b>Integ</b>rated <b>Develo</b>pment <b>Enviro</b>nment (IDE), CLI <b>a</b>nd <b>w</b>eb.
- **Specs** <b>imple</b>ment **spec-driven development**: <b>inst</b>ead <b>o</b>f "<b>ju</b>st <b>gene</b>rate <b>co</b>de", <b>y</b>ou <b>tu</b>rn <b>a</b> <b>pro</b>mpt <b>in</b>to <b>thr</b>ee <b>revie</b>wable <b>docum</b>ents: **requirements** (<b>us</b>er <b>stor</b>ies <b>wi</b>th <b>accep</b>tance <b>crit</b>eria) → **design** (<b>archit</b>ecture, <b>da</b>ta <b>mod</b>els, <b>inter</b>faces) → **tasks** (<b>a</b>n <b>impleme</b>ntation <b>check</b>list). <b>Co</b>de <b>i</b>s <b>th</b>en <b>gener</b>ated <b>ta</b>sk <b>b</b>y <b>ta</b>sk <b>wi</b>th <b>rev</b>iew. **Bugfix specs** <b>d</b>o <b>t</b>he <b>sa</b>me <b>f</b>or <b>defe</b>cts.
- **Steering** <b>fil</b>es (<b>i</b>n `.kiro/steering`) <b>a</b>re <b>persi</b>stent <b>proj</b>ect <b>rul</b>es: <b>cod</b>ing <b>stand</b>ards, <b>te</b>ch <b>sta</b>ck, <b>conven</b>tions <b>th</b>at <b>t</b>he AI <b>foll</b>ows.
- **Hooks** <b>a</b>re <b>age</b>nt <b>acti</b>ons <b>trigg</b>ered <b>b</b>y <b>eve</b>nts, <b>su</b>ch <b>a</b>s <b>fi</b>le <b>sa</b>ve (<b>upd</b>ate <b>tes</b>ts/<b>do</b>cs, <b>r</b>un <b>a</b> <b>secu</b>rity <b>sc</b>an).
- <b>Al</b>so: **Model Context Protocol (MCP)** <b>serv</b>ers (<b>a</b> <b>stan</b>dard <b>w</b>ay <b>t</b>o <b>gi</b>ve <b>t</b>he AI <b>too</b>ls <b>a</b>nd <b>da</b>ta), <b>cus</b>tom <b>age</b>nts <b>a</b>nd <b>s</b>ub-<b>age</b>nts, <b>checkp</b>oints/<b>rew</b>ind, **headless mode for CI**, <b>clo</b>ud <b>sess</b>ions, <b>mod</b>els <b>inclu</b>ding <b>Cla</b>ude <b>a</b>nd <b>oth</b>ers, <b>enter</b>prise SSO/IAM <b>cont</b>rols.

**What AI tools do for developers (exam vocabulary).** **Intelligent code completion**, **code generation from natural language or specs**, **automated code reviews** (<b>bu</b>gs, <b>sty</b>le, <b>be</b>st <b>pract</b>ices <b>o</b>n <b>pu</b>ll <b>requ</b>ests), **refactoring suggestions**, **security scanning** (<b>vulnerab</b>ilities, <b>ha</b>rd-<b>cod</b>ed <b>secr</b>ets, <b>injec</b>tion <b>ris</b>ks), **explaining code**, **generating unit tests**, **upgrading/transforming code** (<b>lang</b>uage <b>o</b>r <b>runt</b>ime <b>vers</b>ion <b>upgr</b>ades), **troubleshooting from errors/logs**, <b>gener</b>ating **Infrastructure as Code (IaC)** (<b>templ</b>ates <b>descr</b>ibing <b>clo</b>ud <b>resou</b>rces).

**Responsible use.** <b>Rev</b>iew <b>gener</b>ated <b>co</b>de (<b>correc</b>tness, <b>secu</b>rity, <b>lice</b>nses); <b>ke</b>ep <b>secr</b>ets <b>o</b>ut <b>o</b>f <b>prom</b>pts; <b>enfo</b>rce <b>stee</b>ring <b>rul</b>es/<b>stand</b>ards; <b>r</b>un <b>tes</b>ts <b>a</b>nd <b>scan</b>ners <b>i</b>n CI; <b>gi</b>ve <b>age</b>nts **least-privilege** <b>to</b>ol <b>permis</b>sions (<b>on</b>ly <b>wh</b>at <b>th</b>ey <b>ne</b>ed).

**Exam traps**
- "<b>Gene</b>rate <b>co</b>de <b>fr</b>om <b>writ</b>ten <b>requir</b>ements <b>wi</b>th <b>a</b> <b>revie</b>wable <b>des</b>ign <b>a</b>nd <b>ta</b>sk <b>li</b>st" → **Kiro specs**.
- "<b>Automat</b>ically <b>r</b>un <b>a</b> <b>che</b>ck <b>when</b>ever <b>fil</b>es <b>a</b>re <b>sav</b>ed" → **Kiro hooks**.
- "<b>Enfo</b>rce <b>te</b>am <b>conven</b>tions <b>i</b>n AI-<b>gener</b>ated <b>co</b>de" → **steering**.

### Integrating managed AWS AI services (skill 1.1.10) `[also: AIP, AIF]`

**What it is.** <b>Inst</b>ead <b>o</b>f <b>trai</b>ning <b>yo</b>ur <b>o</b>wn <b>mod</b>el, <b>y</b>ou <b>ca</b>ll AWS-<b>hos</b>ted AI <b>thro</b>ugh <b>a</b>n API. **Foundation models (FMs / large language models)** <b>a</b>re <b>lar</b>ge <b>p</b>re-<b>trai</b>ned <b>mod</b>els <b>th</b>at <b>re</b>ad <b>a</b>nd <b>wri</b>te <b>te</b>xt (<b>a</b>nd <b>ima</b>ges); <b>y</b>ou <b>se</b>nd <b>a</b> **prompt** <b>a</b>nd <b>g</b>et <b>a</b> <b>compl</b>etion. <b>Usa</b>ge <b>i</b>s <b>meas</b>ured <b>i</b>n **tokens** (<b>wo</b>rd <b>fragm</b>ents); <b>y</b>ou <b>p</b>ay <b>p</b>er <b>inp</b>ut <b>a</b>nd <b>out</b>put <b>tok</b>en.

**Amazon Bedrock** <b>i</b>s <b>t</b>he <b>serve</b>rless <b>gate</b>way <b>t</b>o <b>ma</b>ny <b>found</b>ation <b>mod</b>els: <b>Ama</b>zon (<b>No</b>va), <b>Anthr</b>opic (<b>Cla</b>ude), <b>Me</b>ta (<b>Lla</b>ma), <b>Mist</b>ral, <b>Coh</b>ere, AI21, DeepSeek, OpenAI <b>op</b>en-<b>wei</b>ght <b>mod</b>els <b>a</b>nd <b>mo</b>re, <b>beh</b>ind <b>o</b>ne API <b>wi</b>th <b>n</b>o <b>serv</b>ers.
- **Model access**: <b>ena</b>ble <b>acc</b>ess <b>t</b>o <b>mod</b>els (<b>so</b>me <b>requ</b>ire <b>accep</b>ting <b>prov</b>ider <b>ter</b>ms). IAM <b>permi</b>ssion `bedrock:InvokeModel` <b>c</b>an <b>b</b>e <b>sco</b>ped <b>t</b>o <b>spec</b>ific <b>mod</b>el ARNs. **Inference profiles** <b>ena</b>ble **cross-Region inference** (<b>requ</b>ests <b>rou</b>ted <b>acr</b>oss <b>Regi</b>ons <b>f</b>or <b>hig</b>her <b>throu</b>ghput); **application inference profiles** <b>a</b>dd <b>ta</b>gs <b>f</b>or <b>co</b>st <b>trac</b>king.
- **Runtime APIs**: **`Converse` / `ConverseStream`** <b>gi</b>ve <b>a</b> **unified message format across models**: <b>sys</b>tem <b>prom</b>pts, <b>mul</b>ti-<b>tu</b>rn <b>ch</b>at, **tool use / function calling** (<b>t</b>he <b>mod</b>el <b>as</b>ks <b>yo</b>ur <b>co</b>de <b>t</b>o <b>r</b>un <b>a</b> <b>func</b>tion), <b>guard</b>rails, <b>docu</b>ment/<b>ima</b>ge <b>inp</b>ut. **`InvokeModel` / `InvokeModelWithResponseStream`** <b>ta</b>ke <b>a</b> **model-specific** JSON <b>bo</b>dy. <b>Param</b>eters: `temperature` (<b>rando</b>mness), `topP`, `maxTokens`, `stopSequences`. <b>T</b>he <b>resp</b>onse <b>repo</b>rts `usage` (<b>inp</b>ut/<b>out</b>put <b>tok</b>ens) <b>a</b>nd `stopReason` (`end_turn`, `max_tokens`, `tool_use`, `guardrail_intervened`).
- **Throughput options**: **on-demand** (<b>quo</b>tas <b>o</b>n <b>requ</b>ests <b>a</b>nd <b>tok</b>ens <b>p</b>er <b>min</b>ute; <b>excee</b>ding <b>giv</b>es `ThrottlingException` → <b>back</b>off, <b>cro</b>ss-<b>Reg</b>ion <b>infer</b>ence, <b>o</b>r <b>a</b> <b>quo</b>ta <b>incr</b>ease), **Provisioned Throughput** (<b>rese</b>rved <b>mod</b>el <b>uni</b>ts; <b>requ</b>ired <b>f</b>or <b>so</b>me <b>cus</b>tom <b>mod</b>els), **batch inference** (<b>asynch</b>ronous <b>jo</b>bs <b>ov</b>er <b>da</b>ta <b>i</b>n S3 <b>a</b>t <b>low</b>er <b>co</b>st), <b>late</b>ncy-<b>optim</b>ized <b>infer</b>ence <b>f</b>or <b>so</b>me <b>mod</b>els, <b>a</b>nd **prompt caching** (<b>reu</b>se <b>a</b> <b>lo</b>ng <b>pro</b>mpt <b>pre</b>fix <b>t</b>o <b>c</b>ut <b>late</b>ncy <b>a</b>nd <b>co</b>st).
- **Knowledge Bases** = <b>mana</b>ged **Retrieval-Augmented Generation (RAG)**. RAG <b>fix</b>es <b>t</b>he <b>prob</b>lem <b>th</b>at <b>a</b> <b>mod</b>el <b>do</b>es <b>n</b>ot <b>kn</b>ow <b>yo</b>ur <b>docum</b>ents: <b>y</b>ou **retrieve** <b>rele</b>vant <b>pass</b>ages <b>a</b>nd <b>a</b>dd <b>th</b>em <b>t</b>o <b>t</b>he <b>pro</b>mpt. <b>A</b> <b>Knowl</b>edge <b>Ba</b>se <b>inge</b>sts <b>docum</b>ents <b>fr</b>om S3 (<b>a</b>nd <b>oth</b>er <b>sour</b>ces) → <b>spl</b>its <b>in</b>to <b>chu</b>nks → **embeds** <b>th</b>em (<b>tur</b>ns <b>te</b>xt <b>in</b>to <b>num</b>ber <b>vect</b>ors <b>th</b>at <b>capt</b>ure <b>mean</b>ing) → <b>sto</b>res <b>th</b>em <b>i</b>n <b>a</b> <b>vec</b>tor <b>sto</b>re (OpenSearch <b>Serve</b>rless, <b>Aur</b>ora PostgreSQL <b>pgve</b>ctor, S3 <b>Vect</b>ors, <b>oth</b>ers). `Retrieve` <b>retu</b>rns <b>matc</b>hing <b>chu</b>nks; `RetrieveAndGenerate` <b>retri</b>eves <b>a</b>nd <b>answ</b>ers <b>wi</b>th **citations**.
- **Agents**: <b>a</b>n <b>age</b>nt <b>h</b>as <b>instru</b>ctions, **action groups** (<b>Lam</b>bda <b>funct</b>ions, <b>o</b>r **return of control** <b>t</b>o <b>yo</b>ur <b>a</b>pp, <b>defi</b>ned <b>b</b>y OpenAPI/<b>func</b>tion <b>sche</b>mas), <b>knowl</b>edge <b>bas</b>es, <b>mem</b>ory, <b>a</b>nd <b>opti</b>onal **user confirmation** <b>bef</b>ore <b>acti</b>ons. <b>Y</b>ou <b>ca</b>ll `InvokeAgent`.
- <b>Al</b>so: **Guardrails** (<b>cont</b>ent <b>filt</b>ers; <b>Dom</b>ain 2), **Prompt management** (<b>versi</b>oned <b>templ</b>ates), **Flows** (<b>vis</b>ual <b>workf</b>lows <b>link</b>ing <b>prom</b>pts, KBs, <b>Lam</b>bda), **model evaluation**, **custom models** (<b>fi</b>ne-<b>tun</b>ing, <b>conti</b>nued <b>p</b>re-<b>trai</b>ning, <b>distil</b>lation; <b>impo</b>rted <b>mod</b>els).

**Amazon Bedrock AgentCore** <b>i</b>s <b>a</b> <b>plat</b>form <b>t</b>o **deploy and operate AI agents** <b>bui</b>lt <b>wi</b>th <b>a</b>ny <b>frame</b>work (<b>Stra</b>nds, LangGraph, CrewAI) <b>a</b>nd <b>a</b>ny <b>mod</b>el:
- **Runtime**: <b>serve</b>rless, <b>sess</b>ion-<b>isol</b>ated <b>host</b>ing <b>f</b>or <b>age</b>nts/<b>too</b>ls, <b>supp</b>orts <b>lo</b>ng-<b>runn</b>ing <b>sess</b>ions.
- **Gateway**: <b>tur</b>ns APIs <b>a</b>nd <b>Lam</b>bda <b>funct</b>ions <b>in</b>to **MCP**-<b>compa</b>tible <b>too</b>ls <b>f</b>or <b>age</b>nts.
- **Identity**: <b>age</b>nt <b>iden</b>tity <b>a</b>nd **Open Authorization (OAuth)/credential management** <b>s</b>o <b>a</b>n <b>age</b>nt <b>c</b>an <b>ca</b>ll <b>too</b>ls <b>o</b>n <b>a</b> <b>us</b>er's <b>beh</b>alf; <b>inbo</b>und <b>au</b>th <b>wi</b>th <b>iden</b>tity <b>provi</b>ders <b>su</b>ch <b>a</b>s <b>Cogn</b>ito.
- **Memory**: <b>sho</b>rt- <b>a</b>nd <b>lo</b>ng-<b>te</b>rm.
- **Code Interpreter** <b>a</b>nd **Browser**: <b>bui</b>lt-<b>i</b>n <b>sandb</b>oxed <b>too</b>ls.
- **Observability**: <b>tra</b>ces/<b>metr</b>ics <b>i</b>n CloudWatch <b>v</b>ia OpenTelemetry, <b>pl</b>us **policy controls** <b>o</b>n <b>whi</b>ch <b>too</b>ls <b>a</b>n <b>age</b>nt <b>m</b>ay <b>ca</b>ll.

**Amazon Quick** (<b>Qui</b>ck <b>Sui</b>te) <b>i</b>s AWS's AI-<b>powe</b>red <b>busi</b>ness <b>works</b>pace: <b>ch</b>at <b>age</b>nts <b>ov</b>er <b>comp</b>any <b>da</b>ta <b>a</b>nd <b>conne</b>cted <b>ap</b>ps, <b>rese</b>arch, <b>autom</b>ated <b>workf</b>lows (<b>flo</b>ws/<b>automa</b>tions) <b>a</b>nd <b>Busi</b>ness <b>Intell</b>igence (BI; <b>Qui</b>ck <b>Sig</b>ht, <b>whi</b>ch <b>i</b>s <b>o</b>ut <b>o</b>f <b>sco</b>pe <b>f</b>or DVA). <b>Devel</b>opers <b>conn</b>ect <b>da</b>ta <b>sour</b>ces <b>a</b>nd <b>acti</b>ons <b>s</b>o <b>busi</b>ness <b>use</b>rs <b>c</b>an <b>u</b>se <b>age</b>nts <b>o</b>n <b>th</b>em.

**Calling AI from your app.** <b>U</b>se <b>t</b>he SDK `bedrock-runtime` <b>cli</b>ent. <b>Str</b>eam <b>respo</b>nses <b>t</b>o <b>t</b>he <b>us</b>er <b>inter</b>face (WebSocket API <b>Gate</b>way, <b>o</b>r <b>Lam</b>bda **response streaming** / <b>func</b>tion URLs <b>wi</b>th `RESPONSE_STREAM`). <b>Han</b>dle <b>throt</b>tling <b>wi</b>th <b>back</b>off. <b>S</b>et <b>time</b>outs <b>lo</b>ng <b>eno</b>ugh <b>f</b>or <b>gener</b>ation (<b>Lam</b>bda <b>all</b>ows <b>u</b>p <b>t</b>o 15 <b>m</b>in, <b>b</b>ut API <b>Gate</b>way <b>cu</b>ts <b>o</b>ff <b>a</b>t 29 <b>s</b> → <b>u</b>se <b>strea</b>ming <b>o</b>r <b>a</b>n <b>asynch</b>ronous <b>patt</b>ern). <b>L</b>og <b>tok</b>en <b>usa</b>ge, <b>b</b>ut <b>ke</b>ep <b>sensi</b>tive <b>prom</b>pts <b>a</b>nd <b>outp</b>uts <b>o</b>ut <b>o</b>f <b>lo</b>gs (<b>Dom</b>ain 2).

**Choosing.**

| <b>Ne</b>ed | <b>Pi</b>ck |
|---|---|
| <b>O</b>ne <b>co</b>de <b>pa</b>th <b>acr</b>oss <b>ma</b>ny <b>mod</b>els, <b>wi</b>th <b>to</b>ol <b>u</b>se | **Converse API** |
| <b>Answ</b>ers <b>ov</b>er <b>comp</b>any <b>docum</b>ents <b>wi</b>th <b>citat</b>ions | **Knowledge Bases** (`RetrieveAndGenerate`) |
| <b>Mod</b>el <b>mu</b>st <b>ca</b>ll <b>busi</b>ness APIs, <b>optio</b>nally <b>wi</b>th <b>confir</b>mation | **Bedrock Agents** <b>act</b>ion <b>gro</b>up (<b>o</b>r AgentCore <b>Gate</b>way) |
| <b>Dep</b>loy <b>a</b>ny-<b>frame</b>work <b>age</b>nt <b>secu</b>rely <b>a</b>t <b>sca</b>le <b>wi</b>th <b>sess</b>ion <b>isola</b>tion | **AgentCore** |
| <b>Che</b>ap <b>overn</b>ight <b>bu</b>lk <b>jo</b>bs | **Batch inference** |

**Exam traps**
- "<b>Sin</b>gle <b>co</b>de <b>pa</b>th <b>th</b>at <b>wor</b>ks <b>acr</b>oss <b>mult</b>iple <b>mod</b>els <b>wi</b>th <b>to</b>ol <b>u</b>se" → **Converse API**.
- "<b>Ans</b>wer <b>quest</b>ions <b>ov</b>er <b>comp</b>any <b>docum</b>ents <b>i</b>n S3 <b>wi</b>th <b>citat</b>ions" → **Knowledge Bases (`RetrieveAndGenerate`)**.
- "<b>Age</b>nt <b>mu</b>st <b>ca</b>ll <b>o</b>ur <b>ord</b>er API, <b>wi</b>th <b>us</b>er <b>confir</b>mation" → **Bedrock Agents action group** (<b>o</b>r AgentCore <b>Gate</b>way).
- "<b>Clas</b>sify 1 <b>mill</b>ion <b>docum</b>ents <b>chea</b>ply <b>overn</b>ight" → **batch inference**.
- "<b>Sh</b>ow <b>tok</b>ens <b>a</b>s <b>th</b>ey <b>a</b>re <b>gener</b>ated" → **ConverseStream**.
- "<b>Dep</b>loy <b>a</b>n <b>age</b>nt <b>secu</b>rely <b>a</b>t <b>sca</b>le <b>wi</b>th <b>p</b>er-<b>sess</b>ion <b>isola</b>tion, <b>mana</b>ged <b>to</b>ol <b>acc</b>ess <b>a</b>nd <b>observa</b>bility" → **AgentCore**.

---

## Task 1.2: Develop code for AWS Lambda

### Lambda configuration (skill 1.2.2) `[also: DOP, SAA]`

**What Lambda is.** AWS <b>Lam</b>bda <b>ru</b>ns <b>yo</b>ur <b>co</b>de **without you managing servers**. <b>Y</b>ou <b>upl</b>oad <b>a</b> <b>func</b>tion; AWS <b>ru</b>ns <b>i</b>t <b>wh</b>en <b>somet</b>hing <b>trig</b>gers <b>i</b>t (<b>a</b>n HTTP <b>requ</b>est, <b>a</b> <b>que</b>ue <b>mess</b>age, <b>a</b> <b>fi</b>le <b>upl</b>oad), <b>sca</b>les <b>i</b>t <b>automat</b>ically <b>fr</b>om <b>ze</b>ro <b>t</b>o <b>thous</b>ands <b>o</b>f <b>cop</b>ies, <b>a</b>nd <b>bil</b>ls <b>p</b>er <b>millis</b>econd <b>o</b>f <b>r</b>un <b>ti</b>me. <b>Thi</b>nk <b>o</b>f <b>a</b> <b>ta</b>xi <b>inst</b>ead <b>o</b>f <b>own</b>ing <b>a</b> <b>c</b>ar: <b>y</b>ou <b>p</b>ay <b>on</b>ly <b>f</b>or <b>t</b>he <b>ri</b>de.

**How a run works.** <b>Wh</b>en <b>a</b>n <b>invoc</b>ation <b>arri</b>ves, <b>Lam</b>bda <b>nee</b>ds <b>a</b>n **execution environment** (<b>a</b> <b>sma</b>ll <b>sand</b>box <b>wi</b>th <b>yo</b>ur <b>co</b>de <b>a</b>nd <b>runt</b>ime). <b>I</b>f <b>no</b>ne <b>i</b>s <b>fr</b>ee <b>i</b>t <b>crea</b>tes <b>o</b>ne: <b>th</b>at <b>i</b>s <b>a</b> **cold start** (<b>down</b>load <b>co</b>de, <b>sta</b>rt <b>runt</b>ime, <b>r</b>un <b>yo</b>ur **init code**, <b>t</b>he <b>pa</b>rt <b>outs</b>ide <b>t</b>he <b>hand</b>ler). <b>After</b>wards <b>t</b>he <b>enviro</b>nment <b>i</b>s <b>ke</b>pt <b>wa</b>rm <b>a</b>nd <b>reu</b>sed <b>f</b>or <b>lat</b>er <b>invoca</b>tions (**warm start**), <b>skip</b>ping <b>t</b>he <b>set</b>up. <b>S</b>o <b>cre</b>ate SDK <b>clie</b>nts, <b>data</b>base <b>connec</b>tions <b>a</b>nd <b>lo</b>ad <b>con</b>fig <b>i</b>n <b>t</b>he <b>in</b>it <b>co</b>de, <b>outs</b>ide <b>t</b>he <b>hand</b>ler, <b>s</b>o <b>wa</b>rm <b>cal</b>ls <b>reu</b>se <b>th</b>em.

**Core settings.**
- **Runtime**: <b>No</b>de.<b>j</b>s, <b>Pyt</b>hon, <b>Ja</b>va, .NET, <b>Ru</b>by; <b>G</b>o <b>a</b>nd <b>oth</b>ers <b>v</b>ia `provided.al2023` (<b>a</b>n OS-<b>on</b>ly <b>runt</b>ime); **custom runtimes** <b>v</b>ia <b>t</b>he <b>Runt</b>ime API <b>a</b>nd <b>a</b> `bootstrap` <b>fi</b>le. **Architecture**: x86_64 <b>o</b>r **arm64 (Graviton, ~20% cheaper)**.
- **Handler**: <b>t</b>he <b>ent</b>ry <b>poi</b>nt, `file.function`. <b>Pyt</b>hon: `app.lambda_handler(event, context)`; <b>No</b>de: `index.handler` (<b>asy</b>nc/<b>awa</b>it); <b>Ja</b>va: `package.Class::method`. `event` <b>i</b>s <b>t</b>he <b>inp</b>ut <b>da</b>ta; <b>t</b>he **context** <b>obj</b>ect <b>off</b>ers `aws_request_id`, `get_remaining_time_in_millis()`, `function_name`, <b>mem</b>ory <b>lim</b>it, <b>l</b>og <b>gro</b>up.
- **Memory**: 128 MB–10,240 MB. <b>Y</b>ou <b>d</b>o <b>n</b>ot <b>pi</b>ck CPU: <b>i</b>t <b>sca</b>les **proportionally with memory** (<b>abo</b>ut 1 <b>virt</b>ual CPU [vCPU] <b>a</b>t 1,769 MB, <b>u</b>p <b>t</b>o 6 vCPUs). <b>S</b>o <b>a</b> CPU-<b>bou</b>nd <b>func</b>tion <b>i</b>s <b>sp</b>ed <b>u</b>p <b>b</b>y <b>add</b>ing <b>mem</b>ory.
- **Timeout**: 1 <b>s</b> <b>t</b>o **15 min**, <b>defa</b>ult <b>on</b>ly **3 s**.
- **Ephemeral storage** (`/tmp`): 512 MB <b>t</b>o 10 GB; <b>tempo</b>rary <b>scra</b>tch <b>spa</b>ce.
- **Environment variables**: <b>k</b>ey/<b>val</b>ues <b>pas</b>sed <b>t</b>o <b>t</b>he <b>co</b>de (<b>data</b>base <b>nam</b>es, <b>feat</b>ure <b>sett</b>ings), <b>u</b>p <b>t</b>o **4 KB total**, <b>encry</b>pted <b>a</b>t <b>re</b>st <b>wi</b>th <b>a</b>n AWS <b>mana</b>ged <b>k</b>ey (<b>o</b>r <b>yo</b>ur <b>cust</b>omer <b>mana</b>ged <b>k</b>ey; <b>cons</b>ole **encryption helpers** <b>supp</b>ort <b>cli</b>ent-<b>si</b>de <b>encry</b>ption). <b>Rese</b>rved <b>nam</b>es <b>incl</b>ude `AWS_REGION`, `AWS_LAMBDA_FUNCTION_NAME`, `_HANDLER`. <b>F</b>or **secrets** <b>u</b>se <b>Secr</b>ets <b>Mana</b>ger <b>o</b>r <b>Param</b>eter <b>Sto</b>re <b>v</b>ia <b>t</b>he **AWS Parameters and Secrets Lambda Extension**, <b>whi</b>ch <b>cac</b>hes <b>val</b>ues <b>beh</b>ind <b>a</b> <b>loc</b>al HTTP <b>endp</b>oint.

**Concurrency (how many copies run at once).** <b>O</b>ne <b>enviro</b>nment <b>hand</b>les <b>o</b>ne <b>requ</b>est <b>a</b>t <b>a</b> <b>ti</b>me, <b>s</b>o 100 <b>simult</b>aneous <b>requ</b>ests <b>ne</b>ed 100 <b>enviro</b>nments.
- **Account limit**: <b>defa</b>ult 1,000 <b>concu</b>rrent <b>execu</b>tions <b>p</b>er <b>Reg</b>ion (<b>rai</b>se <b>b</b>y <b>quo</b>ta <b>requ</b>est). <b>Scal</b>ing <b>spe</b>ed: <b>u</b>p <b>t</b>o **1,000 extra concurrent executions every 10 seconds per function**.
- **Reserved concurrency**: <b>se</b>ts <b>asi</b>de <b>capa</b>city <b>f</b>or <b>o</b>ne <b>func</b>tion **and caps it** <b>a</b>t <b>th</b>at <b>num</b>ber. <b>U</b>se <b>i</b>t <b>t</b>o <b>guara</b>ntee <b>capa</b>city, <b>o</b>r <b>t</b>o <b>thro</b>ttle <b>a</b> <b>func</b>tion <b>o</b>n <b>purp</b>ose (<b>t</b>o <b>prot</b>ect <b>a</b> <b>data</b>base). <b>Sett</b>ing <b>i</b>t <b>t</b>o 0 <b>disa</b>bles <b>t</b>he <b>func</b>tion.
- **Provisioned concurrency**: <b>kee</b>ps <b>a</b> <b>num</b>ber <b>o</b>f <b>enviro</b>nments **pre-initialized and ready**, <b>s</b>o <b>the</b>re <b>a</b>re **no cold starts**. <b>Appl</b>ies <b>t</b>o <b>a</b> <b>vers</b>ion/<b>ali</b>as, <b>c</b>an <b>au</b>to <b>sca</b>le (<b>Applic</b>ation <b>Au</b>to <b>Scal</b>ing), <b>a</b>nd <b>i</b>s <b>bil</b>led <b>whi</b>le <b>confi</b>gured.
- **SnapStart** (<b>Ja</b>va, <b>Pyt</b>hon, .NET): <b>Lam</b>bda <b>snaps</b>hots <b>t</b>he <b>enviro</b>nment <b>aft</b>er <b>in</b>it <b>a</b>nd **restores from the snapshot** <b>o</b>n <b>sca</b>le-<b>o</b>ut, <b>cutt</b>ing <b>co</b>ld <b>sta</b>rt <b>ti</b>me. <b>Wor</b>ks <b>o</b>n <b>publi</b>shed <b>vers</b>ions <b>on</b>ly; <b>u</b>se <b>runt</b>ime <b>hoo</b>ks <b>t</b>o <b>refr</b>esh <b>thi</b>ngs <b>th</b>at <b>mu</b>st <b>b</b>e <b>uni</b>que <b>o</b>r <b>fre</b>sh <b>aft</b>er <b>rest</b>ore (<b>ran</b>dom <b>see</b>ds, <b>creden</b>tials, <b>connec</b>tions).

**Layers.** <b>A</b> <b>lay</b>er <b>i</b>s <b>a</b> **zip of libraries, custom runtimes or data** <b>th</b>at <b>i</b>s <b>extra</b>cted <b>t</b>o `/opt` <b>a</b>nd <b>sha</b>red <b>b</b>y <b>ma</b>ny <b>funct</b>ions (<b>s</b>o <b>y</b>ou <b>d</b>o <b>n</b>ot <b>repac</b>kage <b>a</b> <b>b</b>ig <b>libr</b>ary <b>in</b>to <b>ea</b>ch). <b>U</b>p <b>t</b>o **5 layers** <b>p</b>er <b>func</b>tion; <b>func</b>tion + <b>lay</b>ers <b>mu</b>st <b>tot</b>al ≤ **250 MB unzipped**. <b>Lay</b>ers <b>a</b>re <b>versi</b>oned <b>a</b>nd <b>c</b>an <b>b</b>e <b>sha</b>red <b>v</b>ia <b>lay</b>er <b>permis</b>sions. <b>Th</b>ey <b>d</b>o <b>n</b>ot <b>app</b>ly <b>t</b>o **container image** <b>funct</b>ions (<b>bui</b>ld <b>depend</b>encies <b>in</b>to <b>t</b>he <b>ima</b>ge <b>inst</b>ead).

**Extensions.** <b>Hel</b>per <b>prog</b>rams <b>th</b>at <b>r</b>un **alongside** <b>yo</b>ur <b>func</b>tion <b>i</b>n <b>t</b>he <b>sa</b>me <b>enviro</b>nment, <b>f</b>or <b>monit</b>oring, <b>secr</b>ets <b>cach</b>ing <b>o</b>r <b>l</b>og <b>ship</b>ping. **Internal** <b>exten</b>sions <b>r</b>un <b>i</b>n-<b>proc</b>ess (<b>v</b>ia <b>lang</b>uage <b>wrap</b>pers/<b>e</b>nv <b>va</b>rs); **external** <b>exten</b>sions <b>a</b>re <b>sepa</b>rate <b>proce</b>sses <b>i</b>n `/opt/extensions` <b>wi</b>th <b>the</b>ir <b>o</b>wn <b>lifec</b>ycle <b>thro</b>ugh <b>t</b>he **Extensions API** (<b>a</b>nd <b>c</b>an <b>sh</b>ip <b>lo</b>gs <b>v</b>ia <b>t</b>he **Telemetry API**). <b>Th</b>ey <b>sha</b>re <b>mem</b>ory <b>a</b>nd CPU <b>a</b>nd <b>c</b>an <b>ext</b>end <b>t</b>he <b>dura</b>tion (<b>t</b>he <b>shut</b>down <b>pha</b>se).

**Versions and aliases.** <b>Publi</b>shing <b>a</b> **version** <b>free</b>zes <b>co</b>de + <b>con</b>fig <b>in</b>to <b>a</b>n <b>immut</b>able <b>snap</b>shot <b>wi</b>th <b>i</b>ts <b>o</b>wn ARN (<b>e</b>.<b>g</b>. `:3`); `$LATEST` <b>i</b>s <b>t</b>he <b>muta</b>ble <b>work</b>ing <b>co</b>py. <b>A</b>n **alias** (<b>e</b>.<b>g</b>. `prod`) <b>i</b>s <b>a</b> <b>nam</b>ed <b>poin</b>ter <b>t</b>o <b>a</b> <b>vers</b>ion <b>a</b>nd <b>c</b>an **split traffic by weights** <b>betw</b>een <b>t</b>wo <b>vers</b>ions (<b>a</b> **canary** <b>rele</b>ase: <b>se</b>nd 10% <b>t</b>o <b>t</b>he <b>n</b>ew <b>vers</b>ion). <b>Poi</b>nt <b>eve</b>nt <b>sour</b>ces <b>a</b>nd API <b>Gate</b>way <b>a</b>t **aliases**, <b>s</b>o <b>a</b> <b>dep</b>loy <b>i</b>s <b>ju</b>st <b>mov</b>ing <b>t</b>he <b>poin</b>ter.

**Packaging** (<b>mo</b>re <b>i</b>n <b>Dom</b>ain 3): <b>a</b> **zip** (≤ 50 MB <b>dir</b>ect <b>upl</b>oad; ≤ 250 MB <b>unzi</b>pped <b>wh</b>en <b>v</b>ia S3) <b>o</b>r <b>a</b> **container image** (≤ 10 GB, <b>sto</b>red <b>i</b>n <b>Elas</b>tic <b>Conta</b>iner <b>Regi</b>stry [ECR], <b>mu</b>st <b>imple</b>ment <b>t</b>he <b>Lam</b>bda <b>Runt</b>ime API, <b>e</b>.<b>g</b>. AWS <b>ba</b>se <b>ima</b>ges <b>o</b>r <b>t</b>he <b>runt</b>ime <b>inter</b>face <b>cli</b>ent).

**Other features.** **Function URLs** <b>gi</b>ve <b>a</b> <b>func</b>tion <b>i</b>ts <b>o</b>wn <b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol <b>Sec</b>ure (HTTPS) <b>endp</b>oint (<b>au</b>th `AWS_IAM` <b>o</b>r `NONE`, CORS, <b>resp</b>onse <b>strea</b>ming). **Response streaming** (<b>No</b>de.<b>j</b>s <b>mana</b>ged <b>runt</b>ime <b>a</b>nd <b>cus</b>tom <b>runt</b>imes) <b>sen</b>ds <b>out</b>put <b>progres</b>sively, <b>u</b>p <b>t</b>o 20 MB <b>b</b>y <b>defa</b>ult. **Recursive loop detection** <b>sto</b>ps <b>runa</b>way <b>loo</b>ps. **Logging config** <b>se</b>ts JSON <b>v</b>s <b>te</b>xt <b>for</b>mat, <b>l</b>og <b>lev</b>els <b>a</b>nd <b>a</b> <b>cus</b>tom <b>l</b>og <b>gro</b>up. **Code signing** <b>on</b>ly <b>all</b>ows <b>co</b>de <b>sig</b>ned <b>b</b>y <b>appr</b>oved <b>sign</b>ing <b>prof</b>iles.

**Exam traps**
- "<b>Ja</b>va <b>co</b>ld <b>sta</b>rts <b>t</b>oo <b>sl</b>ow" → **SnapStart** (<b>o</b>r <b>provis</b>ioned <b>concur</b>rency).
- "<b>Predic</b>table <b>l</b>ow <b>late</b>ncy <b>a</b>t <b>pe</b>ak" → **provisioned concurrency** <b>o</b>n <b>a</b>n <b>ali</b>as.
- "<b>Func</b>tion <b>overw</b>helms <b>downs</b>tream DB" → **reserved concurrency** (<b>c</b>ap).
- "<b>Sha</b>re <b>a</b> <b>com</b>mon <b>libr</b>ary <b>acr</b>oss <b>funct</b>ions" → **layer**.
- "<b>Func</b>tion <b>tim</b>es <b>o</b>ut <b>a</b>t 3 <b>s</b>" → <b>rai</b>se **timeout** (<b>defa</b>ult <b>i</b>s 3 <b>s</b>).
- "CPU-<b>bou</b>nd <b>func</b>tion <b>sl</b>ow" → <b>rai</b>se **memory** (CPU <b>foll</b>ows).

### Lambda access to private VPC resources (skill 1.2.1) `[also: SAA]`

**The problem.** <b>A</b> <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud (VPC) <b>i</b>s <b>yo</b>ur <b>priv</b>ate <b>netw</b>ork <b>i</b>n AWS. <b>Datab</b>ases, <b>cac</b>hes <b>a</b>nd <b>inte</b>rnal <b>serv</b>ices <b>oft</b>en <b>li</b>ve <b>i</b>n **private subnets** <b>wi</b>th <b>n</b>o <b>pub</b>lic <b>addr</b>ess. <b>B</b>y <b>defa</b>ult <b>a</b> <b>Lam</b>bda <b>func</b>tion <b>ru</b>ns <b>outs</b>ide <b>yo</b>ur VPC (<b>i</b>t <b>c</b>an <b>rea</b>ch <b>t</b>he <b>pub</b>lic <b>inte</b>rnet <b>a</b>nd AWS <b>pub</b>lic <b>endpo</b>ints, <b>b</b>ut <b>n</b>ot <b>yo</b>ur <b>priv</b>ate <b>resou</b>rces). <b>T</b>o <b>rea</b>ch <b>a</b> <b>priv</b>ate <b>data</b>base <b>y</b>ou <b>mu</b>st <b>att</b>ach <b>t</b>he <b>func</b>tion <b>t</b>o <b>t</b>he VPC.

**How it works.**
- <b>Confi</b>gure <b>t</b>he <b>func</b>tion <b>wi</b>th **private subnets** (<b>cho</b>ose ≥ 2 <b>i</b>n <b>diffe</b>rent <b>Availa</b>bility <b>Zon</b>es [AZs], <b>i</b>.<b>e</b>. <b>sepa</b>rate <b>da</b>ta <b>cent</b>ers, <b>f</b>or <b>resil</b>ience) <b>a</b>nd **security groups** (<b>virt</b>ual <b>firew</b>alls). <b>Lam</b>bda <b>crea</b>tes **Hyperplane Elastic Network Interfaces (ENIs)**: <b>virt</b>ual <b>netw</b>ork <b>car</b>ds <b>sha</b>red <b>p</b>er <b>sub</b>net/<b>secu</b>rity-<b>gro</b>up <b>combin</b>ation. <b>Th</b>ey <b>a</b>re <b>crea</b>ted **when you configure the function**, <b>n</b>ot <b>p</b>er <b>invoc</b>ation, <b>s</b>o <b>the</b>re <b>i</b>s <b>n</b>o <b>p</b>er-<b>ca</b>ll <b>pena</b>lty.
- <b>T</b>he <b>execu</b>tion <b>ro</b>le <b>nee</b>ds `AWSLambdaVPCAccessExecutionRole` (<b>permis</b>sions <b>su</b>ch <b>a</b>s `ec2:CreateNetworkInterface`, `DescribeNetworkInterfaces`, `DeleteNetworkInterface`).
- **What it can reach**: RDS/<b>Aur</b>ora (<b>u</b>se **RDS Proxy**, <b>whi</b>ch <b>poo</b>ls <b>data</b>base <b>connec</b>tions <b>beca</b>use <b>thous</b>ands <b>o</b>f <b>Lam</b>bda <b>cop</b>ies <b>wou</b>ld <b>other</b>wise <b>exha</b>ust <b>t</b>he <b>data</b>base's <b>conne</b>ction <b>lim</b>it), ElastiCache, <b>priv</b>ate <b>Applic</b>ation <b>Lo</b>ad <b>Balan</b>cers (ALBs), EC2, <b>Elas</b>tic <b>Fi</b>le <b>Sys</b>tem (EFS) <b>v</b>ia <b>a</b>n **EFS access point** <b>moun</b>ted <b>a</b>t `/mnt/...`.
- **The catch: no internet.** <b>A</b> VPC-<b>atta</b>ched <b>func</b>tion <b>h</b>as <b>n</b>o <b>pub</b>lic <b>Inte</b>rnet <b>Prot</b>ocol (IP) <b>addr</b>ess, <b>s</b>o <b>i</b>t <b>los</b>es <b>inte</b>rnet <b>a</b>nd AWS <b>pub</b>lic <b>endp</b>oint <b>acc</b>ess (<b>ev</b>en <b>i</b>n <b>a</b> <b>pub</b>lic <b>sub</b>net!). <b>Rest</b>ore <b>i</b>t <b>wi</b>th <b>eit</b>her <b>a</b> **NAT (Network Address Translation) gateway** <b>pla</b>ced <b>i</b>n <b>a</b> <b>pub</b>lic <b>sub</b>net (<b>f</b>or <b>t</b>he <b>inte</b>rnet <b>a</b>nd AWS <b>pub</b>lic <b>endpo</b>ints) <b>o</b>r **VPC endpoints**: **gateway** <b>endpo</b>ints <b>f</b>or S3 <b>a</b>nd DynamoDB, **interface** <b>endpo</b>ints <b>f</b>or SQS, <b>Secr</b>ets <b>Mana</b>ger, KMS, <b>Secu</b>rity <b>Tok</b>en <b>Serv</b>ice (STS), <b>Bedr</b>ock <b>a</b>nd <b>oth</b>ers.
- **Security groups**: <b>t</b>he <b>data</b>base's <b>secu</b>rity <b>gro</b>up <b>mu</b>st <b>all</b>ow <b>inbo</b>und <b>traf</b>fic **from the Lambda's security group** <b>o</b>n <b>t</b>he <b>data</b>base <b>po</b>rt.

**Troubleshooting.** <b>Func</b>tion <b>tim</b>es <b>o</b>ut <b>call</b>ing AWS APIs <b>fr</b>om <b>t</b>he VPC → <b>miss</b>ing NAT/<b>endp</b>oint. <b>C</b>an't <b>conn</b>ect <b>t</b>o DB → <b>secu</b>rity <b>gro</b>up <b>rul</b>es. ENI <b>crea</b>tion <b>err</b>ors → <b>sub</b>net <b>o</b>ut <b>o</b>f IP <b>addre</b>sses <b>o</b>r <b>miss</b>ing <b>permis</b>sions. <b>Inte</b>rnet <b>Prot</b>ocol <b>vers</b>ion 6 (IPv6) <b>du</b>al-<b>sta</b>ck <b>i</b>s <b>avail</b>able <b>a</b>s <b>a</b>n <b>opt</b>ion.

**Exam traps**
- "<b>Lam</b>bda <b>mu</b>st <b>que</b>ry RDS <b>i</b>n <b>a</b> <b>priv</b>ate <b>sub</b>net" → **VPC config + security group rule + RDS Proxy**.
- "VPC <b>Lam</b>bda <b>c</b>an't <b>rea</b>ch S3" → **S3 gateway endpoint** (<b>o</b>r NAT).
- "VPC <b>Lam</b>bda <b>c</b>an't <b>ca</b>ll <b>a</b> <b>thi</b>rd-<b>par</b>ty API" → **NAT gateway**.
- "<b>Func</b>tion <b>i</b>s <b>i</b>n <b>a</b> <b>pub</b>lic <b>sub</b>net <b>b</b>ut <b>h</b>as <b>n</b>o <b>inte</b>rnet" → <b>pub</b>lic <b>sub</b>net <b>do</b>es **not** <b>he</b>lp <b>Lam</b>bda; <b>u</b>se NAT.

### Invocation models, event lifecycles and errors (skill 1.2.3) `[also: DOP]`

**Three ways Lambda gets invoked**, <b>a</b>nd <b>th</b>ey <b>fa</b>il <b>ve</b>ry <b>differ</b>ently:
- **Synchronous**: <b>t</b>he <b>cal</b>ler <b>wai</b>ts <b>f</b>or <b>t</b>he <b>res</b>ult (API <b>Gate</b>way, ALB, <b>func</b>tion URL, <b>Cogn</b>ito <b>trig</b>gers, SDK `Invoke`, <b>St</b>ep <b>Funct</b>ions). <b>Lam</b>bda <b>do</b>es **not** <b>ret</b>ry; <b>t</b>he <b>err</b>or <b>go</b>es <b>ba</b>ck <b>t</b>o <b>t</b>he <b>cal</b>ler, <b>w</b>ho <b>deci</b>des.
- **Asynchronous**: <b>t</b>he <b>cal</b>ler <b>han</b>ds <b>ov</b>er <b>a</b>n <b>eve</b>nt <b>a</b>nd <b>ge</b>ts <b>a</b>n <b>immed</b>iate "<b>acce</b>pted" (S3, SNS, EventBridge, CloudWatch <b>Lo</b>gs, CodeCommit, <b>Sim</b>ple <b>Ema</b>il <b>Serv</b>ice [SES], IoT, <b>o</b>r SDK <b>wi</b>th `InvocationType=Event`). <b>Lam</b>bda <b>que</b>ues <b>t</b>he <b>eve</b>nt <b>inter</b>nally <b>a</b>nd **retries on failure**.
- **Event source mapping (ESM)**: <b>Lam</b>bda <b>its</b>elf **polls** <b>a</b> <b>sou</b>rce (SQS, <b>Kine</b>sis, DynamoDB <b>Stre</b>ams, MSK/<b>Kaf</b>ka, <b>Ama</b>zon MQ, DocumentDB) <b>a</b>nd <b>invo</b>kes <b>yo</b>ur <b>func</b>tion <b>wi</b>th <b>batc</b>hes <b>o</b>f <b>reco</b>rds. <b>Ret</b>ry <b>beha</b>vior <b>depe</b>nds <b>o</b>n <b>t</b>he <b>sou</b>rce.

| <b>Invoc</b>ation <b>ty</b>pe | <b>Sour</b>ces | <b>Retr</b>ies | <b>Fail</b>ure <b>hand</b>ling |
|---|---|---|---|
| **Synchronous** (`RequestResponse`) | API <b>Gate</b>way, <b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer (ALB), <b>func</b>tion <b>Unif</b>orm <b>Reso</b>urce <b>Loca</b>tor (URL), <b>Cogn</b>ito <b>trig</b>gers, SDK `Invoke`, <b>St</b>ep <b>Funct</b>ions | <b>No</b>ne <b>b</b>y <b>Lam</b>bda (<b>cal</b>ler <b>deci</b>des) | <b>Err</b>or <b>retu</b>rned <b>t</b>o <b>cal</b>ler |
| **Asynchronous** (`Event`) | S3, SNS, EventBridge, CloudWatch <b>Lo</b>gs, CodeCommit, <b>Sim</b>ple <b>Ema</b>il <b>Serv</b>ice (SES), IoT, SDK <b>wi</b>th `InvocationType=Event` | **2 retries** (<b>config</b>urable 0–2) <b>wi</b>th <b>back</b>off; <b>eve</b>nt <b>ke</b>pt <b>u</b>p <b>t</b>o **6 hours** (<b>config</b>urable `MaximumEventAgeInSeconds` 60 <b>s</b>–6 <b>h</b>) | **Destinations** (<b>o</b>n-<b>succ</b>ess / **on-failure**: SQS, SNS, <b>Lam</b>bda, EventBridge, S3 <b>f</b>or <b>o</b>n-<b>fail</b>ure) <b>o</b>r **DLQ** (SQS/SNS, <b>fail</b>ures <b>on</b>ly, <b>eve</b>nt <b>payl</b>oad <b>on</b>ly) |
| **Event source mapping** (<b>Lam</b>bda <b>pol</b>ls) | **SQS**, **Kinesis**, **DynamoDB Streams**, MSK/<b>Kaf</b>ka, <b>Ama</b>zon MQ, DocumentDB | <b>Stre</b>ams: <b>ret</b>ry <b>t</b>he <b>bat</b>ch <b>unt</b>il <b>succ</b>ess/<b>exp</b>iry (**blocks the shard**); SQS: <b>mess</b>age <b>retu</b>rns <b>aft</b>er <b>visib</b>ility <b>time</b>out | <b>Stre</b>ams: `BisectBatchOnFunctionError`, `MaximumRetryAttempts`, `MaximumRecordAgeInSeconds`, **on-failure destination** (SQS/SNS/S3); SQS: **queue's DLQ** (<b>redr</b>ive <b>pol</b>icy), **partial batch response** |

**Why streams "block".** <b>A</b> <b>str</b>eam <b>sha</b>rd <b>i</b>s <b>a</b>n <b>orde</b>red <b>l</b>og, <b>s</b>o <b>Lam</b>bda <b>can</b>not <b>sk</b>ip <b>a</b> <b>fail</b>ing <b>rec</b>ord <b>with</b>out <b>brea</b>king <b>ord</b>er; <b>i</b>t <b>retr</b>ies <b>t</b>he <b>sa</b>me <b>bat</b>ch <b>unt</b>il <b>i</b>t <b>succ</b>eeds <b>o</b>r <b>t</b>he <b>rec</b>ord <b>expi</b>res. <b>O</b>ne "<b>poi</b>son" <b>rec</b>ord <b>c</b>an <b>sta</b>ll <b>t</b>he <b>who</b>le <b>sha</b>rd. <b>T</b>he <b>reme</b>dies: **bisect the batch** (<b>spl</b>it <b>i</b>n <b>ha</b>lf <b>repea</b>tedly <b>t</b>o <b>isol</b>ate <b>t</b>he <b>b</b>ad <b>rec</b>ord), <b>c</b>ap **retry attempts** <b>a</b>nd **record age**, <b>a</b>nd <b>se</b>nd <b>t</b>he <b>fail</b>ures <b>t</b>o <b>a</b>n **on-failure destination**.

**Destinations vs DLQ.** <b>Bo</b>th <b>capt</b>ure <b>fai</b>led <b>asy</b>nc <b>eve</b>nts. **Destinations** <b>incl</b>ude <b>t</b>he **request and the response/error context** <b>a</b>nd <b>al</b>so <b>supp</b>ort **success** <b>eve</b>nts, <b>s</b>o <b>pre</b>fer <b>th</b>em. <b>A</b> **DLQ** (SQS <b>o</b>r SNS) <b>on</b>ly <b>catc</b>hes <b>fail</b>ures <b>a</b>nd <b>on</b>ly <b>t</b>he <b>eve</b>nt <b>payl</b>oad.

**Partial batch responses.** <b>I</b>f <b>o</b>ne <b>mess</b>age <b>i</b>n <b>a</b> <b>bat</b>ch <b>o</b>f 10 <b>fai</b>ls, <b>b</b>y <b>defa</b>ult <b>t</b>he <b>who</b>le <b>bat</b>ch <b>i</b>s <b>retr</b>ied (<b>t</b>he 9 <b>go</b>od <b>on</b>es <b>a</b>re <b>reproc</b>essed). <b>Ena</b>ble `ReportBatchItemFailures` <b>a</b>nd <b>ret</b>urn `{"batchItemFailures": [{"itemIdentifier": "<messageId or sequenceNumber>"}]}` <b>s</b>o **only the failed items** <b>a</b>re <b>retr</b>ied. <b>Wor</b>ks <b>f</b>or SQS, <b>Kine</b>sis <b>a</b>nd DynamoDB <b>Stre</b>ams.

**SQS ESM settings.** <b>Bat</b>ch <b>si</b>ze <b>u</b>p <b>t</b>o 10,000 <b>f</b>or <b>stan</b>dard <b>que</b>ues (10 <b>f</b>or FIFO); **batching window** <b>u</b>p <b>t</b>o 5 <b>m</b>in (<b>wa</b>it <b>t</b>o <b>fi</b>ll <b>a</b> <b>bat</b>ch); **maximum concurrency** <b>f</b>or <b>t</b>he ESM (2–1,000) <b>ca</b>ps <b>h</b>ow <b>f</b>ar <b>Lam</b>bda <b>sca</b>les <b>o</b>n <b>th</b>is <b>que</b>ue; <b>scal</b>ing <b>u</b>p <b>t</b>o 1,250 <b>concu</b>rrent; FIFO <b>proce</b>sses <b>mess</b>age <b>gro</b>ups <b>i</b>n <b>ord</b>er.

**Event filtering.** ESMs (SQS, <b>Kine</b>sis, DynamoDB, <b>Mana</b>ged <b>Strea</b>ming <b>f</b>or <b>Apa</b>che <b>Kaf</b>ka [MSK]) <b>supp</b>ort <b>fil</b>ter <b>patt</b>erns <b>s</b>o <b>n</b>on-<b>matc</b>hing <b>reco</b>rds <b>d</b>o <b>n</b>ot <b>inv</b>oke <b>t</b>he <b>func</b>tion <b>a</b>t <b>a</b>ll (<b>a</b>nd <b>a</b>re <b>disca</b>rded/<b>skip</b>ped), <b>sav</b>ing <b>co</b>st.

**Error types.** **Function errors** (<b>unhan</b>dled <b>excep</b>tions → `FunctionError` <b>hea</b>der <b>a</b>nd <b>err</b>or <b>obj</b>ect); **invocation errors** (<b>throt</b>tling `TooManyRequestsException` 429, <b>permi</b>ssion <b>prob</b>lems, <b>payl</b>oad <b>t</b>oo <b>lar</b>ge: <b>sy</b>nc **6 MB**, <b>asy</b>nc **1 MB**; <b>old</b>er <b>mate</b>rial <b>sa</b>ys 256 KB <b>f</b>or <b>asy</b>nc); **timeouts** (`Task timed out after X seconds`). <b>Beca</b>use <b>asy</b>nc <b>a</b>nd ESM <b>deli</b>very <b>i</b>s <b>a</b>t-<b>lea</b>st-<b>on</b>ce, **idempotency is required**.

**Exam traps**
- "<b>Ke</b>ep <b>fai</b>led S3-<b>trigg</b>ered <b>eve</b>nts <b>f</b>or <b>anal</b>ysis <b>wi</b>th <b>err</b>or <b>deta</b>ils" → **on-failure destination**.
- "<b>O</b>ne <b>b</b>ad <b>Kine</b>sis <b>rec</b>ord <b>blo</b>cks <b>t</b>he <b>sha</b>rd" → **bisect + max retries + on-failure destination**.
- "<b>On</b>ly <b>fai</b>led SQS <b>mess</b>ages <b>sho</b>uld <b>b</b>e <b>retr</b>ied" → **partial batch response**.
- "<b>Lam</b>bda <b>sca</b>les <b>t</b>oo <b>mu</b>ch <b>a</b>nd <b>overw</b>helms DB <b>fr</b>om SQS" → **ESM maximum concurrency** (<b>o</b>r <b>rese</b>rved <b>concur</b>rency).
- "<b>Sy</b>nc <b>cal</b>ler <b>ge</b>ts <b>a</b>n <b>err</b>or <b>a</b>nd <b>nob</b>ody <b>retr</b>ies" → <b>synchr</b>onous <b>invo</b>kes <b>a</b>re <b>nev</b>er <b>retr</b>ied <b>b</b>y <b>Lam</b>bda.

### Integrating Lambda with other services (skill 1.2.4) `[also: DOP]`

**Two permission directions, often confused.**
- **Execution role** (<b>a</b>n IAM <b>ro</b>le): <b>wh</b>at <b>t</b>he **function may do** (<b>ca</b>ll DynamoDB, <b>wri</b>te <b>lo</b>gs). ESMs <b>al</b>so <b>u</b>se <b>t</b>he <b>execu</b>tion <b>ro</b>le <b>t</b>o **read** <b>fr</b>om <b>t</b>he <b>sou</b>rce (`sqs:ReceiveMessage`, `kinesis:GetRecords`).
- **Resource-based policy** (<b>atta</b>ched <b>t</b>o <b>t</b>he <b>func</b>tion): **who may invoke the function**: `lambda:InvokeFunction` <b>gran</b>ted <b>t</b>o `s3.amazonaws.com`, `sns.amazonaws.com`, `events.amazonaws.com`, `apigateway.amazonaws.com`, <b>o</b>r <b>anot</b>her <b>acco</b>unt.

**Common integrations.**
- **API Gateway**: <b>t</b>he <b>pro</b>xy <b>eve</b>nt <b>carr</b>ies `httpMethod`, `path`, `headers`, `queryStringParameters`, `pathParameters`, `body` <b>a</b>nd `requestContext` (<b>inclu</b>ding <b>autho</b>rizer <b>cla</b>ims); <b>y</b>ou <b>ret</b>urn <b>t</b>he <b>pro</b>xy <b>resp</b>onse. **Lambda authorizers** (<b>tok</b>en <b>o</b>r <b>requ</b>est <b>ty</b>pe) <b>r</b>un <b>cus</b>tom <b>au</b>th <b>co</b>de <b>a</b>nd <b>ret</b>urn <b>a</b>n IAM <b>pol</b>icy <b>pl</b>us <b>cont</b>ext; <b>resu</b>lts <b>a</b>re <b>cac</b>hed <b>f</b>or <b>a</b> TTL.
- **ALB** <b>a</b>s <b>a</b> <b>trig</b>ger: <b>t</b>he <b>eve</b>nt <b>h</b>as `requestContext.elb`; <b>the</b>re <b>i</b>s <b>a</b> <b>mul</b>ti-<b>val</b>ue <b>head</b>ers <b>opt</b>ion; <b>t</b>he <b>resp</b>onse <b>nee</b>ds `statusCode`, `statusDescription`, <b>head</b>ers <b>a</b>nd <b>bo</b>dy.
- **DynamoDB**: SDK <b>rea</b>ds/<b>wri</b>tes <b>fr</b>om <b>t</b>he <b>func</b>tion; <b>a</b> **DynamoDB Streams ESM** <b>deli</b>vers <b>batc</b>hes <b>o</b>f `Records`, <b>ea</b>ch <b>wi</b>th `eventName` (`INSERT`/`MODIFY`/`REMOVE`) <b>a</b>nd `dynamodb.NewImage`/`OldImage`.
- **S3**: <b>eve</b>nt <b>notific</b>ations <b>trig</b>ger <b>funct</b>ions; <b>t</b>he SDK <b>rea</b>ds/<b>wri</b>tes <b>obje</b>cts; **S3 Object Lambda** <b>trans</b>forms <b>da</b>ta <b>o</b>n <b>t</b>he <b>f</b>ly <b>dur</b>ing GET.
- <b>Oth</b>ers: SQS/<b>Kine</b>sis/MSK ESMs, SNS <b>subscri</b>ptions, EventBridge <b>rul</b>es/<b>Sched</b>uler, <b>St</b>ep <b>Funct</b>ions <b>tas</b>ks, <b>Cogn</b>ito <b>us</b>er <b>po</b>ol <b>trig</b>gers, CloudWatch <b>Lo</b>gs <b>subscri</b>ptions, CloudFront **Lambda@Edge**.

**Invoking Lambda from code**: `Invoke` <b>wi</b>th `InvocationType` `RequestResponse` (<b>sy</b>nc), `Event` (<b>asy</b>nc) <b>o</b>r `DryRun` (<b>permi</b>ssion <b>che</b>ck <b>on</b>ly); <b>a</b> <b>quali</b>fier <b>sele</b>cts <b>a</b> <b>vers</b>ion/<b>ali</b>as.

**Exam traps**
- "S3 <b>c</b>an't <b>trig</b>ger <b>t</b>he <b>func</b>tion" → <b>miss</b>ing **resource-based policy**.
- "<b>Func</b>tion <b>c</b>an't <b>re</b>ad <b>fr</b>om <b>t</b>he SQS <b>que</b>ue" → **execution role** <b>permis</b>sions.
- "<b>Ret</b>urn 401/403 <b>bas</b>ed <b>o</b>n <b>a</b> <b>cus</b>tom <b>tok</b>en" → **Lambda authorizer**.

---

## Task 1.3: Use data stores in application development

### Data lifecycles (skill 1.3.1) `[also: SAA]`

**What it is.** <b>Da</b>ta <b>sho</b>uld <b>n</b>ot <b>li</b>ve <b>fore</b>ver <b>a</b>t <b>fu</b>ll <b>pri</b>ce. <b>A</b> **lifecycle** <b>i</b>s <b>a</b> <b>ru</b>le <b>th</b>at <b>automat</b>ically <b>mov</b>es <b>da</b>ta <b>t</b>o <b>chea</b>per <b>stor</b>age <b>o</b>r <b>dele</b>tes <b>i</b>t <b>wh</b>en <b>i</b>t <b>ag</b>es. <b>With</b>out <b>i</b>t, <b>stor</b>age <b>a</b>nd <b>lo</b>gs <b>gr</b>ow <b>fore</b>ver <b>a</b>nd <b>s</b>o <b>d</b>o <b>yo</b>ur <b>cos</b>ts.

- **S3 Lifecycle**: <b>rul</b>es <b>th</b>at **transition** <b>obje</b>cts <b>betw</b>een <b>stor</b>age <b>clas</b>ses (<b>Stan</b>dard → <b>Stan</b>dard-<b>Infre</b>quent <b>Acc</b>ess [<b>Stan</b>dard-IA], <b>a</b>t <b>lea</b>st 30 <b>da</b>ys → <b>Glac</b>ier <b>Inst</b>ant/<b>Flex</b>ible → <b>De</b>ep <b>Arch</b>ive: <b>ea</b>ch <b>chea</b>per <b>t</b>o <b>sto</b>re <b>b</b>ut <b>slo</b>wer <b>o</b>r <b>cost</b>lier <b>t</b>o <b>re</b>ad), **expire** (<b>del</b>ete) <b>curr</b>ent <b>vers</b>ions, <b>trans</b>ition/<b>exp</b>ire **noncurrent** (<b>o</b>ld) <b>vers</b>ions <b>i</b>n <b>a</b> <b>versi</b>oned <b>buc</b>ket, <b>del</b>ete <b>expi</b>red **delete markers**, <b>a</b>nd **abort incomplete multipart uploads** (<b>aband</b>oned <b>upl</b>oad <b>pie</b>ces <b>th</b>at <b>sti</b>ll <b>co</b>st <b>mon</b>ey). <b>Rul</b>es <b>c</b>an <b>fil</b>ter <b>b</b>y <b>pre</b>fix, <b>ta</b>gs <b>a</b>nd <b>obj</b>ect <b>si</b>ze. <b>Wat</b>ch <b>t</b>he **minimum storage durations** (<b>Infre</b>quent <b>Acc</b>ess [IA] 30, <b>Glac</b>ier <b>Inst</b>ant <b>Retri</b>eval [<b>Glac</b>ier IR]/<b>Flex</b>ible 90, <b>De</b>ep <b>Arch</b>ive 180 <b>da</b>ys) <b>a</b>nd <b>mini</b>mum <b>obj</b>ect <b>siz</b>es, <b>whi</b>ch <b>aff</b>ect <b>co</b>st.
- **DynamoDB TTL** (<b>Ti</b>me <b>T</b>o <b>Li</b>ve): <b>a</b>dd <b>a</b> <b>Num</b>ber <b>attri</b>bute <b>hold</b>ing <b>a</b>n **epoch-seconds** <b>exp</b>iry <b>times</b>tamp <b>a</b>nd <b>ena</b>ble TTL <b>o</b>n <b>i</b>t. DynamoDB <b>dele</b>tes <b>expi</b>red <b>ite</b>ms **in the background**, <b>typic</b>ally <b>wit</b>hin <b>a</b> <b>f</b>ew <b>da</b>ys <b>o</b>f <b>exp</b>iry (<b>n</b>ot <b>insta</b>ntly) <b>a</b>t **no Write Capacity Unit (WCU) cost**. <b>Expi</b>red <b>ite</b>ms <b>m</b>ay <b>sti</b>ll <b>sh</b>ow <b>u</b>p <b>i</b>n <b>rea</b>ds <b>unt</b>il <b>dele</b>ted, <b>s</b>o <b>fil</b>ter <b>b</b>y <b>exp</b>iry <b>i</b>n <b>quer</b>ies. TTL <b>delet</b>ions <b>app</b>ear <b>i</b>n **DynamoDB Streams** (<b>identi</b>fiable <b>b</b>y `userIdentity` `dynamodb.amazonaws.com`), <b>lett</b>ing <b>y</b>ou <b>arch</b>ive <b>th</b>em <b>t</b>o S3.
- **ElastiCache TTL**: `EXPIRE` / `SET ... EX` <b>p</b>er <b>k</b>ey. <b>Wh</b>en <b>mem</b>ory <b>i</b>s <b>fu</b>ll <b>a</b>n **eviction policy** (`allkeys-lru`, `volatile-lru`, ...) <b>deci</b>des <b>wh</b>at <b>t</b>o <b>dr</b>op.
- **Retention periods** (<b>h</b>ow <b>lo</b>ng <b>da</b>ta <b>i</b>s <b>ke</b>pt): **CloudWatch Logs** <b>reten</b>tion <b>i</b>s <b>s</b>et <b>p</b>er <b>l</b>og <b>gro</b>up <b>a</b>nd **never expires by default**; **Kinesis** 24 <b>h</b>–365 <b>da</b>ys; **SQS** 1 <b>m</b>in–14 <b>da</b>ys; **DynamoDB Streams** 24 <b>h</b>; **RDS** <b>back</b>ups 0–35 <b>da</b>ys; **S3 Object Lock** <b>reten</b>tion; **ECR lifecycle policies** <b>f</b>or <b>ima</b>ges; <b>St</b>ep <b>Funct</b>ions <b>hist</b>ory 90 <b>da</b>ys.

**Exam traps**
- "<b>Del</b>ete <b>sess</b>ion <b>reco</b>rds 24 <b>hou</b>rs <b>aft</b>er <b>crea</b>tion <b>automat</b>ically, <b>n</b>o <b>co</b>st" → **DynamoDB TTL**.
- "<b>Mo</b>ve <b>lo</b>gs <b>t</b>o <b>chea</b>per <b>stor</b>age <b>aft</b>er 30 <b>da</b>ys, <b>del</b>ete <b>aft</b>er 1 <b>ye</b>ar" → **S3 Lifecycle**.
- "<b>L</b>og <b>cos</b>ts <b>grow</b>ing <b>fore</b>ver" → <b>s</b>et **log group retention**.

### Choosing data stores by access pattern (skill 1.3.2) `[also: SAA]`

**The idea.** <b>The</b>re <b>i</b>s <b>n</b>o <b>be</b>st <b>data</b>base; <b>ea</b>ch <b>i</b>s <b>bui</b>lt <b>f</b>or <b>a</b> <b>diffe</b>rent **access pattern** (<b>h</b>ow <b>y</b>ou <b>re</b>ad <b>a</b>nd <b>wri</b>te). <b>Pi</b>ck <b>b</b>y <b>ask</b>ing <b>h</b>ow <b>t</b>he <b>a</b>pp <b>wi</b>ll <b>fet</b>ch <b>da</b>ta.

- **DynamoDB** <b>i</b>s <b>a</b> <b>serve</b>rless **key-value / document** <b>data</b>base: <b>y</b>ou <b>lo</b>ok <b>ite</b>ms <b>u</b>p <b>b</b>y <b>k</b>ey <b>a</b>nd <b>i</b>t <b>answ</b>ers <b>i</b>n <b>sin</b>gle-<b>dig</b>it <b>millis</b>econds <b>a</b>t <b>a</b>ny <b>sca</b>le, <b>wi</b>th <b>a</b> <b>flex</b>ible <b>sch</b>ema.
- **RDS / Aurora** <b>a</b>re <b>mana</b>ged **relational** (SQL) <b>datab</b>ases: <b>tab</b>les <b>wi</b>th <b>joi</b>ns, <b>a</b>d-<b>h</b>oc <b>quer</b>ies <b>a</b>nd <b>mul</b>ti-<b>tab</b>le <b>transa</b>ctions.
- **ElastiCache** <b>i</b>s <b>a</b>n <b>i</b>n-<b>mem</b>ory <b>sto</b>re (<b>s</b>ub-<b>millis</b>econd): **Valkey/Redis OSS** <b>supp</b>orts <b>ri</b>ch <b>struc</b>tures (<b>sor</b>ted <b>se</b>ts <b>f</b>or <b>leader</b>boards, <b>coun</b>ters, <b>p</b>ub/<b>s</b>ub, <b>ra</b>te <b>limi</b>ting, <b>sess</b>ions) <b>a</b>nd <b>persis</b>tence; **Memcached** <b>i</b>s <b>a</b> <b>sim</b>ple <b>mul</b>ti-<b>thre</b>aded <b>cac</b>he <b>wi</b>th <b>n</b>o <b>persis</b>tence.
- **S3** <b>i</b>s <b>obj</b>ect <b>stor</b>age <b>f</b>or <b>fil</b>es <b>o</b>f <b>a</b>ny <b>si</b>ze: <b>med</b>ia, <b>sta</b>tic <b>ass</b>ets, <b>da</b>ta <b>lak</b>es, <b>back</b>ups.
- **EFS** <b>i</b>s <b>a</b> <b>sha</b>red <b>netw</b>ork <b>fi</b>le <b>sys</b>tem; **EBS** <b>i</b>s <b>a</b> <b>blo</b>ck <b>di</b>sk <b>f</b>or <b>a</b> <b>sin</b>gle EC2 <b>inst</b>ance.
- **OpenSearch** <b>do</b>es <b>fu</b>ll-<b>te</b>xt <b>sea</b>rch <b>a</b>nd <b>l</b>og <b>analy</b>tics; **Athena** <b>ru</b>ns SQL <b>ov</b>er <b>fil</b>es <b>i</b>n S3.

| <b>Acc</b>ess <b>patt</b>ern | <b>Sto</b>re |
|---|---|
| <b>K</b>ey-<b>val</b>ue <b>look</b>ups, <b>mass</b>ive <b>sca</b>le, <b>sin</b>gle-<b>dig</b>it <b>m</b>s, <b>serve</b>rless, <b>flex</b>ible <b>sch</b>ema | **DynamoDB** |
| <b>Relat</b>ional <b>da</b>ta, <b>joi</b>ns, <b>a</b>d-<b>h</b>oc SQL, <b>transa</b>ctions <b>acr</b>oss <b>tab</b>les | **RDS / Aurora** |
| <b>S</b>ub-<b>millis</b>econd <b>rea</b>ds, <b>sess</b>ions, <b>leader</b>boards, <b>coun</b>ters, <b>p</b>ub/<b>s</b>ub, <b>ra</b>te <b>limi</b>ting | **ElastiCache (Valkey/Redis OSS)** |
| <b>Sim</b>ple <b>distri</b>buted <b>cac</b>he, <b>mul</b>ti-<b>thre</b>aded, <b>n</b>o <b>persis</b>tence | **ElastiCache Memcached** |
| <b>Fil</b>es/<b>obje</b>cts, <b>med</b>ia, <b>sta</b>tic <b>ass</b>ets, <b>da</b>ta <b>la</b>ke, <b>back</b>ups, <b>lar</b>ge <b>payl</b>oads | **S3** |
| <b>Arch</b>ive | **S3 Glacier** <b>clas</b>ses |
| <b>Sha</b>red <b>fi</b>le <b>sys</b>tem <b>f</b>or <b>conta</b>iners/<b>Lam</b>bda | **EFS** |
| <b>Blo</b>ck <b>stor</b>age <b>f</b>or <b>o</b>ne EC2 <b>inst</b>ance | **Elastic Block Store (EBS)** |
| <b>Fu</b>ll-<b>te</b>xt <b>sea</b>rch, <b>l</b>og <b>analy</b>tics | **OpenSearch** |
| SQL <b>ov</b>er <b>fil</b>es <b>i</b>n S3 | **Athena** |

**Common combinations**: <b>a</b> DynamoDB <b>it</b>em <b>hold</b>ing <b>a</b>n **S3 pointer** <b>f</b>or <b>lar</b>ge <b>obje</b>cts (<b>ite</b>ms <b>m</b>ax <b>o</b>ut <b>a</b>t 400 KB); RDS + ElastiCache <b>i</b>n <b>fro</b>nt; S3 <b>f</b>or <b>fil</b>es + DynamoDB <b>a</b>s <b>a</b> <b>meta</b>data <b>ind</b>ex.

**Exam traps**
- "<b>Joi</b>ns <b>a</b>nd <b>comp</b>lex SQL" → **RDS/Aurora**, <b>n</b>ot DynamoDB.
- "<b>Leader</b>board / <b>sess</b>ions <b>wi</b>th <b>s</b>ub-<b>millis</b>econd <b>rea</b>ds" → **ElastiCache Redis/Valkey**.
- "<b>Sto</b>re 50 MB <b>docum</b>ents" → **S3**, <b>wi</b>th <b>a</b> <b>poin</b>ter <b>i</b>n <b>t</b>he <b>data</b>base.

### Caching solutions by data store (skill 1.3.3) `[also: SAA]`

**What caching is.** <b>A</b> **cache** <b>kee</b>ps <b>a</b> <b>co</b>py <b>o</b>f <b>frequ</b>ently <b>re</b>ad <b>da</b>ta <b>i</b>n <b>a</b> <b>fas</b>ter <b>pla</b>ce <b>s</b>o <b>repe</b>ated <b>rea</b>ds <b>sk</b>ip <b>t</b>he <b>sl</b>ow, <b>expen</b>sive <b>sou</b>rce. <b>I</b>t <b>tra</b>des <b>a</b> <b>lit</b>tle **freshness** (<b>t</b>he <b>co</b>py <b>c</b>an <b>b</b>e <b>sta</b>le) <b>f</b>or <b>spe</b>ed <b>a</b>nd <b>low</b>er <b>lo</b>ad. <b>A</b> **cache hit** <b>i</b>s <b>a</b> <b>re</b>ad <b>answ</b>ered <b>fr</b>om <b>t</b>he <b>cac</b>he; <b>a</b> **miss** <b>go</b>es <b>t</b>o <b>t</b>he <b>sou</b>rce.

| <b>Da</b>ta <b>sto</b>re | <b>Cach</b>ing <b>cho</b>ice |
|---|---|
| **DynamoDB** | **DynamoDB Accelerator (DAX)** (API-<b>compa</b>tible, <b>micros</b>econd, <b>wri</b>te-<b>thro</b>ugh <b>it</b>em <b>cac</b>he + <b>que</b>ry <b>cac</b>he; <b>event</b>ually <b>consi</b>stent <b>rea</b>ds <b>on</b>ly; <b>i</b>n VPC) <b>o</b>r ElastiCache <b>f</b>or <b>comp</b>uted <b>resu</b>lts |
| **RDS/Aurora** | **ElastiCache** (<b>la</b>zy <b>load</b>ing/<b>wri</b>te-<b>thro</b>ugh <b>i</b>n <b>a</b>pp <b>co</b>de); <b>Aur</b>ora <b>repl</b>icas <b>f</b>or <b>re</b>ad <b>scal</b>ing; RDS <b>Pro</b>xy <b>i</b>s <b>n</b>ot <b>a</b> <b>cac</b>he |
| **S3 / static content** | **CloudFront** (<b>ed</b>ge <b>cac</b>he) |
| **API responses** | **API Gateway caching** (REST) <b>o</b>r CloudFront |
| **Computed/session data** | ElastiCache (<b>Val</b>key/<b>Red</b>is OSS) |
| **Lambda** | <b>I</b>n-<b>mem</b>ory <b>varia</b>bles <b>i</b>n <b>in</b>it <b>sco</b>pe (<b>p</b>er <b>enviro</b>nment), `/tmp`, <b>Param</b>eters <b>a</b>nd <b>Secr</b>ets <b>exten</b>sion <b>cac</b>he |

**Why these.** **DAX** <b>i</b>s <b>a</b> <b>cac</b>he <b>bui</b>lt <b>f</b>or DynamoDB <b>th</b>at <b>spe</b>aks <b>t</b>he <b>sa</b>me API, <b>s</b>o <b>add</b>ing <b>i</b>t <b>nee</b>ds <b>alm</b>ost <b>n</b>o <b>co</b>de <b>cha</b>nge; <b>i</b>t <b>ser</b>ves <b>repe</b>ated <b>rea</b>ds <b>i</b>n <b>micros</b>econds. <b>F</b>or SQL <b>datab</b>ases <b>the</b>re <b>i</b>s <b>n</b>o <b>autom</b>atic <b>cac</b>he, <b>s</b>o <b>yo</b>ur **application** <b>tal</b>ks <b>t</b>o ElastiCache. **CloudFront** <b>i</b>s <b>a</b> <b>Cont</b>ent <b>Deli</b>very <b>Netw</b>ork (CDN): <b>cop</b>ies <b>o</b>f <b>fil</b>es <b>a</b>t <b>ed</b>ge <b>locat</b>ions <b>ne</b>ar <b>use</b>rs. **RDS Proxy** <b>poo</b>ls <b>connec</b>tions; <b>i</b>t <b>do</b>es <b>n</b>ot <b>cac</b>he <b>da</b>ta.

**Caching strategies** (<b>h</b>ow <b>t</b>he <b>a</b>pp <b>fil</b>ls <b>t</b>he <b>cac</b>he):
- **Lazy loading (cache-aside)**: <b>re</b>ad <b>fr</b>om <b>t</b>he <b>cac</b>he; <b>o</b>n <b>a</b> <b>mi</b>ss <b>re</b>ad <b>t</b>he <b>data</b>base <b>a</b>nd <b>sto</b>re <b>t</b>he <b>res</b>ult. <b>On</b>ly <b>reque</b>sted <b>da</b>ta <b>i</b>s <b>cac</b>hed, <b>b</b>ut <b>t</b>he <b>fir</b>st <b>re</b>ad <b>i</b>s <b>sl</b>ow <b>a</b>nd <b>da</b>ta <b>c</b>an <b>b</b>e <b>sta</b>le <b>unt</b>il <b>i</b>ts TTL <b>expi</b>res.
- **Write-through**: <b>upd</b>ate <b>t</b>he <b>cac</b>he <b>when</b>ever <b>y</b>ou <b>wri</b>te <b>t</b>o <b>t</b>he <b>data</b>base. <b>Alw</b>ays <b>fre</b>sh, <b>b</b>ut <b>eve</b>ry <b>wri</b>te <b>cos</b>ts <b>mo</b>re <b>a</b>nd <b>unu</b>sed <b>da</b>ta <b>fil</b>ls <b>t</b>he <b>cac</b>he.
- <b>A</b>dd <b>a</b> **TTL** <b>t</b>o <b>every</b>thing, <b>a</b>nd <b>inval</b>idate <b>o</b>n <b>wri</b>tes <b>whe</b>re <b>fresh</b>ness <b>matt</b>ers. <b>Oft</b>en <b>comb</b>ine <b>la</b>zy <b>load</b>ing + TTL.

**Exam traps**
- "DynamoDB <b>rea</b>ds <b>ne</b>ed <b>micros</b>econds <b>wi</b>th <b>n</b>o <b>co</b>de <b>chan</b>ges" → **DAX**.
- "<b>Cac</b>he <b>resu</b>lts <b>o</b>f <b>expen</b>sive SQL <b>quer</b>ies" → **ElastiCache lazy loading**.
- "<b>Leader</b>board" → **Redis sorted sets**.
- "<b>Ne</b>ed <b>stro</b>ngly <b>consi</b>stent <b>rea</b>ds" → DAX <b>do</b>es <b>n</b>ot <b>he</b>lp (<b>i</b>t <b>ser</b>ves <b>event</b>ually <b>consi</b>stent <b>rea</b>ds).

### Amazon DynamoDB for developers (skill 1.3.4) `[also: SAA]`

**What it is.** DynamoDB <b>i</b>s <b>a</b> **fully managed NoSQL key-value and document database**. <b>Inst</b>ead <b>o</b>f <b>tab</b>les <b>wi</b>th <b>joi</b>ns, <b>y</b>ou <b>sto</b>re **items** (<b>li</b>ke <b>ro</b>ws) <b>i</b>n <b>a</b> <b>tab</b>le <b>a</b>nd <b>fet</b>ch <b>th</b>em <b>b</b>y <b>k</b>ey; AWS <b>spre</b>ads <b>t</b>he <b>da</b>ta <b>acr</b>oss <b>ma</b>ny <b>serv</b>ers (<b>parti</b>tions) <b>a</b>nd <b>kee</b>ps <b>rea</b>ds <b>a</b>nd <b>wri</b>tes <b>fa</b>st <b>n</b>o <b>mat</b>ter <b>h</b>ow <b>b</b>ig <b>t</b>he <b>tab</b>le <b>gro</b>ws. <b>The</b>re <b>i</b>s <b>noth</b>ing <b>t</b>o <b>pat</b>ch <b>o</b>r <b>si</b>ze. <b>T</b>he <b>pri</b>ce <b>o</b>f <b>th</b>at <b>spe</b>ed: <b>y</b>ou <b>mu</b>st **design the table around your access patterns up front**, <b>beca</b>use <b>y</b>ou <b>c</b>an <b>on</b>ly <b>que</b>ry <b>effici</b>ently <b>b</b>y <b>k</b>ey.

**Keys: how items are found.**
- **Partition key** (<b>sim</b>ple <b>prim</b>ary <b>k</b>ey) <b>o</b>r **partition key + sort key** (<b>compo</b>site). DynamoDB <b>has</b>hes <b>t</b>he <b>parti</b>tion <b>k</b>ey <b>t</b>o <b>dec</b>ide <b>whi</b>ch <b>phys</b>ical <b>parti</b>tion <b>sto</b>res <b>t</b>he <b>it</b>em; <b>t</b>he <b>so</b>rt <b>k</b>ey <b>ord</b>ers <b>ite</b>ms **within** <b>a</b> <b>parti</b>tion <b>k</b>ey, <b>enab</b>ling <b>ran</b>ge <b>quer</b>ies.
- <b>Cho</b>ose <b>a</b> **high-cardinality** (<b>ma</b>ny <b>dist</b>inct <b>val</b>ues), <b>eve</b>nly <b>acce</b>ssed <b>parti</b>tion <b>k</b>ey <b>su</b>ch <b>a</b>s `userId` <b>o</b>r `orderId`. <b>L</b>ow-<b>cardin</b>ality <b>ke</b>ys (<b>sta</b>tus, <b>da</b>te) <b>fun</b>nel <b>traf</b>fic <b>t</b>o <b>o</b>ne **hot partition** <b>a</b>nd <b>thro</b>ttle. **Write sharding**: <b>a</b>dd <b>a</b> <b>ran</b>dom/<b>calcu</b>lated <b>suf</b>fix (`2026-11-19#7`) <b>t</b>o <b>spr</b>ead <b>a</b> <b>h</b>ot <b>k</b>ey, <b>th</b>en <b>que</b>ry <b>a</b>ll <b>suff</b>ixes. <b>P</b>er-<b>parti</b>tion <b>lim</b>its: **3,000 Read Capacity Units (RCU) and 1,000 WCU**.

**Items and attributes.** <b>It</b>em <b>m</b>ax <b>si</b>ze **400 KB**. <b>Attri</b>butes <b>a</b>re <b>schem</b>aless (<b>on</b>ly <b>t</b>he <b>k</b>ey <b>attri</b>butes <b>a</b>re <b>requ</b>ired). <b>Typ</b>es: <b>sca</b>lar (<b>S</b> <b>str</b>ing, <b>N</b> <b>num</b>ber, <b>B</b> <b>bin</b>ary, BOOL, NULL), <b>docu</b>ment (<b>M</b> <b>m</b>ap, <b>L</b> <b>li</b>st), <b>se</b>ts (SS, <b>Na</b>me <b>Ser</b>ver [NS] <b>num</b>ber <b>s</b>et, BS).

**Reading: consistency and capacity.** <b>Da</b>ta <b>i</b>s <b>cop</b>ied <b>t</b>o <b>seve</b>ral <b>stor</b>age <b>nod</b>es. <b>A</b>n **eventually consistent** <b>re</b>ad (<b>defa</b>ult) <b>m</b>ay <b>brie</b>fly <b>mi</b>ss <b>a</b> <b>ju</b>st-<b>writ</b>ten <b>cha</b>nge <b>b</b>ut <b>cos</b>ts <b>ha</b>lf; <b>a</b> **strongly consistent** <b>re</b>ad (`ConsistentRead=true`) <b>alw</b>ays <b>retu</b>rns <b>t</b>he <b>lat</b>est. <b>Cos</b>ts: <b>event</b>ually <b>consi</b>stent = 0.5 RCU <b>p</b>er 4 KB; <b>stro</b>ngly <b>consi</b>stent = 1 RCU <b>p</b>er 4 KB; **transactional** <b>rea</b>ds/<b>wri</b>tes <b>co</b>st 2×. <b>Str</b>ong <b>consis</b>tency <b>i</b>s **not available on Global Secondary Indexes (GSIs) or cross-Region global table reads**.

**Capacity math** (<b>provis</b>ioned <b>mo</b>de): RCU = <b>ce</b>il(<b>it</b>em <b>si</b>ze / 4 KB) <b>p</b>er <b>stro</b>ngly <b>consi</b>stent <b>re</b>ad/<b>s</b> (<b>ha</b>lf <b>f</b>or <b>even</b>tual); WCU = <b>ce</b>il(<b>it</b>em <b>si</b>ze / 1 KB) <b>p</b>er <b>wri</b>te/<b>s</b>. <b>Alw</b>ays **round up per item**.
- 50 <b>wri</b>tes/<b>s</b> <b>o</b>f 2.5 KB <b>ite</b>ms → 3 WCU <b>ea</b>ch → **150 WCU**.
- 80 <b>event</b>ually <b>consi</b>stent <b>rea</b>ds/<b>s</b> <b>o</b>f 6 KB <b>ite</b>ms → <b>ce</b>il(6/4) = 2 RCU <b>ea</b>ch × 0.5 → **80 RCU**.

**Capacity modes**: **on-demand** (<b>p</b>ay <b>p</b>er <b>requ</b>est, <b>n</b>o <b>plan</b>ning; <b>go</b>od <b>f</b>or <b>unpredi</b>ctable <b>traf</b>fic) <b>v</b>s **provisioned** (<b>y</b>ou <b>s</b>et RCU/WCU, <b>optio</b>nally <b>wi</b>th <b>au</b>to <b>scal</b>ing; <b>chea</b>per <b>f</b>or <b>ste</b>ady <b>traf</b>fic).

**Operations.**
- `GetItem` (<b>b</b>y <b>fu</b>ll <b>k</b>ey), `PutItem` (<b>crea</b>tes <b>o</b>r **replaces** <b>t</b>he <b>who</b>le <b>it</b>em), `UpdateItem` (<b>cha</b>nge <b>spec</b>ific <b>attri</b>butes <b>wi</b>th **update expressions**: `SET`, `REMOVE`, `ADD`, `DELETE`; **atomic counters** <b>li</b>ke `SET n = n + :inc`), `DeleteItem`.
- **`Query`**: <b>fin</b>ds <b>ite</b>ms <b>b</b>y <b>t</b>he **partition key** (<b>requ</b>ired, <b>equa</b>lity) <b>pl</b>us <b>a</b>n <b>opti</b>onal **sort key condition** (`=`, `<`, `BETWEEN`, `begins_with`). <b>Effic</b>ient <b>beca</b>use <b>i</b>t <b>touc</b>hes <b>o</b>ne <b>parti</b>tion. <b>Retu</b>rns <b>u</b>p <b>t</b>o **1 MB per call** (<b>pagi</b>nate <b>wi</b>th `LastEvaluatedKey`); `ScanIndexForward=false` <b>sor</b>ts <b>desce</b>nding; `Limit` <b>ca</b>ps <b>resu</b>lts. <b>A</b> **`FilterExpression` is applied after reading**, <b>s</b>o <b>i</b>t <b>tri</b>ms <b>t</b>he <b>resp</b>onse <b>b</b>ut <b>y</b>ou **still pay RCU for everything read**.
- **`Scan`**: <b>rea</b>ds <b>t</b>he **entire table**: <b>sl</b>ow <b>a</b>nd <b>expen</b>sive. **Parallel scan** (`Segment`/`TotalSegments`) <b>spe</b>eds <b>i</b>t <b>u</b>p; <b>u</b>se <b>spari</b>ngly (<b>expo</b>rts, <b>analy</b>tics).
- **`ProjectionExpression`** <b>retu</b>rns <b>on</b>ly <b>so</b>me <b>attri</b>butes. **`ExpressionAttributeNames`** (`#n`) <b>le</b>ts <b>y</b>ou <b>u</b>se <b>rese</b>rved <b>wor</b>ds <b>li</b>ke `name` <b>o</b>r `status`. **`ExpressionAttributeValues`** (`:v`) <b>supp</b>lies <b>val</b>ues.
- **Conditional writes**: `ConditionExpression` <b>mak</b>es <b>a</b> <b>wri</b>te <b>succ</b>eed <b>on</b>ly <b>i</b>f <b>a</b> <b>ru</b>le <b>hol</b>ds: `attribute_not_exists(pk)` <b>prev</b>ents <b>overwr</b>iting <b>a</b>n <b>exis</b>ting <b>it</b>em; <b>chec</b>king <b>a</b> **version number** <b>giv</b>es **optimistic locking** (<b>t</b>wo <b>use</b>rs <b>edit</b>ing <b>t</b>he <b>sa</b>me <b>it</b>em: <b>t</b>he <b>sec</b>ond <b>wri</b>te <b>fai</b>ls <b>inst</b>ead <b>o</b>f <b>sile</b>ntly <b>overwr</b>iting). <b>Fail</b>ure <b>rai</b>ses `ConditionalCheckFailedException`.
- **Batch**: `BatchGetItem` (<b>u</b>p <b>t</b>o **100 items / 16 MB**), `BatchWriteItem` (<b>u</b>p <b>t</b>o **25 puts/deletes**; <b>n</b>o <b>upda</b>tes, <b>n</b>o <b>condi</b>tions). <b>Bo</b>th <b>c</b>an <b>ret</b>urn **`UnprocessedItems` / `UnprocessedKeys`**: <b>ret</b>ry <b>tho</b>se <b>wi</b>th <b>back</b>off.
- **Transactions**: `TransactWriteItems` / `TransactGetItems` (<b>u</b>p <b>t</b>o **100 actions**, <b>a</b>ll-<b>o</b>r-<b>noth</b>ing, <b>acr</b>oss <b>tab</b>les, <b>wi</b>th <b>condi</b>tions; <b>ma</b>ke <b>th</b>em <b>idemp</b>otent <b>wi</b>th `ClientRequestToken`).
- **PartiQL**: SQL-<b>compa</b>tible `SELECT/INSERT/UPDATE/DELETE`. <b>A</b> `SELECT` <b>with</b>out <b>a</b> <b>k</b>ey <b>condi</b>tion <b>beco</b>mes <b>a</b> <b>sc</b>an.

**Indexes: querying by something other than the primary key.**
- **GSI (Global Secondary Index)**: <b>a</b> <b>co</b>py <b>o</b>f <b>t</b>he <b>da</b>ta <b>organ</b>ized <b>b</b>y <b>a</b> **different partition (and optional sort) key**. <b>C</b>an <b>b</b>e <b>crea</b>ted <b>a</b>ny <b>ti</b>me; <b>h</b>as <b>i</b>ts **own capacity** (<b>i</b>f <b>t</b>he GSI <b>throt</b>tles, **writes to the base table are throttled too**); **eventually consistent only**; <b>y</b>ou <b>cho</b>ose <b>a</b> **projection** (<b>whi</b>ch <b>attri</b>butes <b>a</b>re <b>cop</b>ied: `KEYS_ONLY`, `INCLUDE`, `ALL`); <b>u</b>p <b>t</b>o 20 <b>p</b>er <b>tab</b>le. <b>A</b> **sparse index** <b>cont</b>ains <b>on</b>ly <b>ite</b>ms <b>th</b>at <b>ha</b>ve <b>t</b>he <b>ind</b>ex <b>k</b>ey <b>attri</b>bute, <b>a</b> <b>che</b>ap <b>w</b>ay <b>t</b>o <b>fil</b>ter (<b>e</b>.<b>g</b>. <b>a</b>n `isOpen` <b>attri</b>bute <b>pres</b>ent <b>on</b>ly <b>o</b>n <b>op</b>en <b>ord</b>ers).
- **LSI (Local Secondary Index)**: **same partition key, different sort key**; **must be created with the table**; <b>sha</b>res <b>t</b>he <b>tab</b>le's <b>capa</b>city; <b>off</b>ers <b>a</b> <b>stro</b>ngly <b>consi</b>stent <b>opt</b>ion; <b>lim</b>its <b>a</b> <b>parti</b>tion <b>k</b>ey <b>val</b>ue's <b>ite</b>ms <b>t</b>o **10 GB**; <b>u</b>p <b>t</b>o 5 <b>p</b>er <b>tab</b>le.

**Single-table design.** <b>Sto</b>re <b>seve</b>ral <b>ent</b>ity <b>typ</b>es <b>i</b>n **one table** <b>usi</b>ng <b>gene</b>ric <b>k</b>ey <b>nam</b>es (`PK=CUSTOMER#123`, `SK=ORDER#2026-11-19`), <b>wi</b>th GSIs "<b>overl</b>oaded" <b>f</b>or <b>alter</b>nate <b>acc</b>ess <b>patt</b>erns. <b>Alw</b>ays <b>des</b>ign <b>fr</b>om <b>t</b>he <b>li</b>st <b>o</b>f <b>acc</b>ess <b>patt</b>erns <b>fir</b>st.

**Other features.** <b>O</b>n-<b>dem</b>and/<b>provis</b>ioned + <b>au</b>to <b>scal</b>ing, **DynamoDB Streams**, **TTL**, **Point-In-Time Recovery (PITR)** (<b>rest</b>ore <b>t</b>o <b>a</b>ny <b>sec</b>ond <b>i</b>n <b>t</b>he <b>la</b>st 35 <b>da</b>ys), **global tables** (<b>mul</b>ti-<b>Reg</b>ion <b>replic</b>ation), **DAX**, **export to S3** (<b>us</b>es <b>n</b>o RCU), **Standard-IA table class** (<b>chea</b>per <b>stor</b>age <b>f</b>or <b>rar</b>ely <b>re</b>ad <b>tab</b>les), **deletion protection**, **DynamoDB Local** (<b>r</b>un <b>i</b>t <b>o</b>n <b>yo</b>ur <b>lap</b>top <b>f</b>or <b>develo</b>pment/<b>test</b>ing), <b>a</b>nd <b>fi</b>ne-<b>grai</b>ned <b>acc</b>ess <b>cont</b>rol <b>wi</b>th `dynamodb:LeadingKeys` (<b>ea</b>ch <b>us</b>er <b>c</b>an <b>tou</b>ch <b>on</b>ly <b>the</b>ir <b>o</b>wn <b>parti</b>tion <b>k</b>ey).

**Choosing an index.**

| <b>Ne</b>ed | <b>Pi</b>ck |
|---|---|
| <b>Diffe</b>rent <b>parti</b>tion <b>k</b>ey (<b>e</b>.<b>g</b>. <b>lo</b>ok <b>u</b>p <b>b</b>y <b>ema</b>il) | **GSI** |
| <b>Sa</b>me <b>parti</b>tion <b>k</b>ey, <b>oth</b>er <b>so</b>rt <b>ord</b>er, <b>str</b>ong <b>consis</b>tency, <b>tab</b>le <b>n</b>ot <b>y</b>et <b>crea</b>ted | **LSI** |
| <b>Fil</b>ter <b>t</b>o <b>a</b> <b>sma</b>ll <b>sub</b>set <b>chea</b>ply | **Sparse GSI** |

**Exam traps**
- "<b>Que</b>ry <b>ord</b>ers <b>b</b>y <b>cust</b>omer <b>a</b>nd <b>da</b>te <b>ran</b>ge" → **PK = customerId, SK = orderDate, `Query` with BETWEEN**.
- "<b>Lo</b>ok <b>u</b>p <b>b</b>y <b>ema</b>il <b>inst</b>ead <b>o</b>f userId" → **GSI on email**.
- "<b>Ne</b>ed <b>a</b> <b>stro</b>ngly <b>consi</b>stent <b>que</b>ry <b>o</b>n <b>a</b>n <b>alter</b>nate <b>so</b>rt <b>k</b>ey" → **LSI** (<b>on</b>ly <b>a</b>t <b>tab</b>le <b>crea</b>tion).
- "<b>Prev</b>ent <b>overwr</b>iting <b>a</b>n <b>exis</b>ting <b>it</b>em" → **`attribute_not_exists` condition**.
- "<b>T</b>wo <b>use</b>rs <b>upda</b>ting <b>t</b>he <b>sa</b>me <b>it</b>em" → **optimistic locking with a version attribute**.
- "<b>Sc</b>an <b>i</b>s <b>sl</b>ow <b>a</b>nd <b>expen</b>sive" → <b>rede</b>sign <b>f</b>or **Query**/GSI.
- "BatchWriteItem <b>retu</b>rns <b>unproc</b>essed <b>ite</b>ms" → **retry with backoff**.
- "FilterExpression, <b>b</b>ut RCU <b>sti</b>ll <b>hi</b>gh" → <b>t</b>he <b>fil</b>ter <b>ru</b>ns <b>aft</b>er <b>t</b>he <b>re</b>ad.

---

## Gotchas and exam traps

- <b>Lam</b>bda **proxy** <b>respo</b>nses <b>mu</b>st <b>incl</b>ude `statusCode` <b>a</b>nd <b>a</b> **string** `body`, <b>o</b>r API <b>Gate</b>way <b>retu</b>rns **502**.
- <b>Wi</b>th <b>pro</b>xy <b>integr</b>ations, **CORS headers come from your Lambda**.
- API <b>Gate</b>way <b>time</b>out **29 s** <b>defa</b>ult, <b>payl</b>oad **10 MB**; <b>Lam</b>bda <b>sy</b>nc <b>payl</b>oad **6 MB**, <b>asy</b>nc **1 MB** (<b>form</b>erly 256 KB).
- **Destinations** > DLQ (<b>incl</b>ude <b>cont</b>ext, <b>supp</b>ort <b>succ</b>ess).
- <b>Str</b>eam ESMs <b>ret</b>ry <b>unt</b>il <b>succ</b>ess → **bisect/max retries/max age/on-failure destination**; SQS → **partial batch response** + <b>que</b>ue DLQ.
- SQS <b>visib</b>ility <b>time</b>out ≥ 6× <b>Lam</b>bda <b>time</b>out <b>f</b>or ESMs.
- VPC <b>Lam</b>bda <b>h</b>as **no internet** <b>with</b>out NAT; <b>u</b>se <b>endpo</b>ints <b>f</b>or AWS <b>serv</b>ices.
- **Reserved concurrency caps**; **provisioned concurrency** <b>remo</b>ves <b>co</b>ld <b>sta</b>rts; **SnapStart** <b>f</b>or <b>Ja</b>va/<b>Pyt</b>hon/.NET.
- <b>Lay</b>ers: <b>m</b>ax 5, 250 MB <b>tot</b>al <b>unzi</b>pped, <b>extra</b>cted <b>t</b>o `/opt`; <b>e</b>nv <b>va</b>rs 4 KB <b>tot</b>al.
- **FilterExpression** <b>doe</b>sn't <b>red</b>uce RCU; **Scan** <b>rea</b>ds <b>every</b>thing.
- **GSI = eventually consistent**; **LSI only at creation**.
- RCU = 4 KB, WCU = 1 KB, <b>transac</b>tional ×2, <b>even</b>tual ×0.5.
- **TTL** <b>nee</b>ds <b>epo</b>ch <b>seco</b>nds <b>Num</b>ber; <b>dele</b>tion <b>i</b>sn't <b>immed</b>iate.
- SDK <b>crede</b>ntial <b>cha</b>in: <b>e</b>nv <b>va</b>rs → <b>fil</b>es/SSO → <b>conta</b>iner → <b>inst</b>ance <b>meta</b>data; <b>nev</b>er <b>ha</b>rd-<b>co</b>de <b>ke</b>ys.
- `PutRecords`/`PutEvents`/`BatchWriteItem` <b>c</b>an **partially fail**: <b>che</b>ck <b>p</b>er-<b>ent</b>ry <b>resu</b>lts.
- <b>Bedr</b>ock `ThrottlingException` → <b>back</b>off, <b>cro</b>ss-<b>Reg</b>ion <b>infer</b>ence <b>prof</b>ile, <b>quo</b>ta <b>incr</b>ease.

## Quick-recall summary

- **Decouple**: SQS (<b>visib</b>ility, <b>lo</b>ng <b>poll</b>ing, DLQ, FIFO <b>gro</b>ups), SNS (<b>filt</b>ers, <b>r</b>aw <b>deli</b>very, <b>f</b>an-<b>o</b>ut), EventBridge (<b>patt</b>erns, PutEvents, <b>Pip</b>es, <b>Sched</b>uler, <b>rep</b>lay), <b>St</b>ep <b>Funct</b>ions (<b>Ret</b>ry/<b>Cat</b>ch, .<b>sy</b>nc, <b>ta</b>sk <b>tok</b>ens, <b>Stan</b>dard <b>v</b>s <b>Expr</b>ess).
- **Resilience**: SDK <b>retr</b>ies <b>wi</b>th <b>back</b>off/<b>jit</b>ter, <b>time</b>outs, <b>idempo</b>tency, <b>grac</b>eful <b>degrad</b>ation, <b>De</b>ad-<b>Let</b>ter <b>Que</b>ues (DLQs)/<b>destin</b>ations.
- **APIs**: API <b>Gate</b>way REST/HTTP/WebSocket, <b>pro</b>xy <b>v</b>s <b>n</b>on-<b>pro</b>xy, <b>mapp</b>ing <b>templ</b>ates (VTL), <b>valid</b>ators + <b>mod</b>els, CORS, <b>throt</b>tling, <b>cach</b>ing.
- **SDK**: <b>crede</b>ntial <b>cha</b>in, <b>pagin</b>ators, <b>wait</b>ers, <b>err</b>or <b>hand</b>ling, CLI/CloudShell.
- **Streams**: KDS (<b>sha</b>rds, <b>parti</b>tion <b>ke</b>ys, KCL, <b>Enha</b>nced <b>F</b>an-<b>O</b>ut [EFO], ESM <b>sett</b>ings), <b>Fire</b>hose (<b>trans</b>form, <b>conv</b>ert), DynamoDB <b>Stre</b>ams.
- **AI**: <b>Ki</b>ro (<b>spe</b>cs, <b>stee</b>ring, <b>hoo</b>ks), <b>Bedr</b>ock (<b>Conv</b>erse, <b>strea</b>ming, <b>infer</b>ence <b>prof</b>iles, KBs, <b>Age</b>nts, <b>bat</b>ch), AgentCore (<b>Runt</b>ime, <b>Gate</b>way, <b>Iden</b>tity, <b>Mem</b>ory, <b>too</b>ls, <b>Observa</b>bility), <b>Ama</b>zon <b>Qui</b>ck.
- **Lambda**: <b>con</b>fig (<b>mem</b>ory, <b>time</b>out, <b>e</b>nv <b>va</b>rs, <b>concur</b>rency <b>typ</b>es, SnapStart, <b>lay</b>ers, <b>exten</b>sions, <b>vers</b>ions/<b>alia</b>ses), VPC <b>acc</b>ess, <b>invoc</b>ation <b>typ</b>es <b>a</b>nd <b>err</b>or <b>hand</b>ling, <b>integr</b>ations <b>a</b>nd <b>permis</b>sions.
- **Data**: <b>lifec</b>ycle (S3 <b>Lifec</b>ycle, TTL, <b>reten</b>tion), <b>sto</b>re <b>cho</b>ice, <b>cach</b>ing <b>p</b>er <b>sto</b>re, DynamoDB <b>ke</b>ys/<b>consis</b>tency/<b>capa</b>city <b>ma</b>th/<b>Que</b>ry <b>v</b>s <b>Sc</b>an/<b>condi</b>tions/<b>transa</b>ctions/<b>inde</b>xes.
