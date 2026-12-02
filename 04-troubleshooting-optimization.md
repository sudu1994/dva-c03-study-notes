# Domain 4: Troubleshooting and Optimization (22%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined <b>a</b>nd <b>assu</b>mes <b>n</b>o <b>earl</b>ier AWS <b>knowl</b>edge. <b>Eve</b>ry <b>monit</b>oring, <b>debug</b>ging <b>a</b>nd <b>perfor</b>mance <b>conc</b>ept (<b>lo</b>gs <b>v</b>s <b>metr</b>ics <b>v</b>s <b>tra</b>ces, <b>hea</b>lth <b>che</b>cks, <b>concur</b>rency, <b>cach</b>ing) <b>i</b>s <b>expla</b>ined <b>fr</b>om <b>ze</b>ro <b>bef</b>ore <b>t</b>he <b>ex</b>am <b>deta</b>ils. <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>al</b>so <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 11 of the 50 scored questions.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>fi</b>nd <b>t</b>he <b>ro</b>ot <b>cau</b>se <b>o</b>f <b>defe</b>cts <b>usi</b>ng <b>lo</b>gs, <b>metr</b>ics <b>a</b>nd <b>tra</b>ces, <b>bui</b>ld <b>go</b>od <b>observa</b>bility <b>in</b>to <b>co</b>de (<b>struc</b>tured <b>lo</b>gs, <b>cus</b>tom <b>metr</b>ics, <b>ale</b>rts, <b>trac</b>ing, <b>hea</b>lth <b>che</b>cks), <b>a</b>nd <b>ma</b>ke <b>applic</b>ations <b>fas</b>ter <b>a</b>nd <b>chea</b>per (<b>concur</b>rency, <b>mem</b>ory/<b>comp</b>ute, <b>messa</b>ging, <b>cach</b>ing, <b>bottl</b>eneck <b>detec</b>tion), <b>inclu</b>ding <b>wi</b>th <b>Artif</b>icial <b>Intell</b>igence (AI) <b>too</b>ls.
>
> <b>Ta</b>gs <b>li</b>ke `[also: DOP]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t <b>i</b>s <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>tas</b>ks <b>a</b>nd <b>ski</b>lls](#exam-tasks-and-skills)
- [<b>Ta</b>sk 4.1: <b>Ass</b>ist <b>i</b>n <b>ro</b>ot <b>cau</b>se <b>anal</b>ysis](#task-41-assist-in-root-cause-analysis)
- [<b>Ta</b>sk 4.2: <b>Logg</b>ing, <b>monit</b>oring <b>a</b>nd <b>observa</b>bility](#task-42-logging-monitoring-and-observability)
- [<b>Ta</b>sk 4.3: <b>Opti</b>mize <b>applic</b>ations](#task-43-optimize-applications)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam tasks and skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial DVA-C03 <b>ex</b>am <b>gui</b>de. <b>Exa</b>ct <b>word</b>ing: https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html

### Task 4.1: Assist in a root cause analysis
- **4.1.1** <b>Deb</b>ug <b>co</b>de <b>a</b>nd <b>serv</b>ice <b>integr</b>ation <b>iss</b>ues.
- **4.1.2** <b>Inter</b>pret <b>applic</b>ation <b>metr</b>ics, <b>lo</b>gs <b>a</b>nd <b>tra</b>ces.
- **4.1.3** <b>Que</b>ry <b>lo</b>gs <b>t</b>o <b>fi</b>nd <b>rele</b>vant <b>da</b>ta.
- **4.1.4** <b>Troubl</b>eshoot <b>deplo</b>yment <b>fail</b>ures <b>usi</b>ng <b>out</b>put <b>lo</b>gs.
- **4.1.5** <b>U</b>se <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices (AWS) AI <b>too</b>ls <b>t</b>o <b>anal</b>yze <b>err</b>ors <b>a</b>nd <b>sugg</b>est <b>fix</b>es.

### Task 4.2: Apply logging, monitoring and observability best practices
- **4.2.1** <b>Imple</b>ment <b>effec</b>tive <b>logg</b>ing (<b>struc</b>tured <b>logg</b>ing <b>o</b>f <b>eve</b>nts <b>a</b>nd <b>us</b>er <b>acti</b>ons).
- **4.2.2** <b>Em</b>it <b>cus</b>tom <b>metr</b>ics <b>fr</b>om <b>co</b>de.
- **4.2.3** <b>Imple</b>ment <b>notifi</b>cation <b>ale</b>rts (<b>quo</b>ta <b>lim</b>its, <b>deplo</b>yment <b>comple</b>tions).
- **4.2.4** <b>Imple</b>ment <b>trac</b>ing <b>wi</b>th AWS <b>serv</b>ices <b>a</b>nd <b>too</b>ls.
- **4.2.5** <b>Moni</b>tor <b>work</b>load <b>hea</b>lth (<b>applic</b>ation <b>hea</b>lth <b>che</b>cks, <b>live</b>ness <b>a</b>nd <b>readi</b>ness <b>pro</b>bes).

### Task 4.3: Optimize applications using AWS services and features
- **4.3.1** <b>App</b>ly <b>concur</b>rency <b>conc</b>epts (<b>Lam</b>bda <b>provis</b>ioned <b>concur</b>rency, <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud [EC2] <b>Au</b>to <b>Scal</b>ing, <b>thr</b>ead <b>poo</b>ls, <b>conne</b>ction <b>pool</b>ing).
- **4.3.2** <b>Opti</b>mize <b>mem</b>ory <b>a</b>nd <b>comp</b>ute.
- **4.3.3** <b>Opti</b>mize <b>messa</b>ging (<b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice [SQS] <b>que</b>ues, <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice [SNS] <b>f</b>an-<b>o</b>ut).
- **4.3.4** <b>Imple</b>ment <b>cach</b>ing (ElastiCache, DynamoDB <b>Accele</b>rator [DAX], CloudFront).
- **4.3.5** <b>Det</b>ect <b>perfor</b>mance <b>bottle</b>necks (CloudWatch).
- **4.3.6** <b>U</b>se AWS AI <b>too</b>ls <b>t</b>o <b>fi</b>nd <b>optimi</b>zation <b>opportu</b>nities.

---

## Task 4.1: Assist in root cause analysis

**The three pillars of observability.** <b>T</b>o <b>under</b>stand <b>a</b> <b>runn</b>ing <b>sys</b>tem <b>y</b>ou <b>re</b>ly <b>o</b>n <b>thr</b>ee <b>kin</b>ds <b>o</b>f <b>telem</b>etry:
- **Logs**: <b>timest</b>amped <b>te</b>xt <b>reco</b>rds <b>o</b>f <b>eve</b>nts ("<b>us</b>er 42 <b>fai</b>led <b>t</b>o <b>l</b>og <b>i</b>n"). <b>Deta</b>iled, <b>b</b>ut <b>y</b>ou <b>mu</b>st <b>sea</b>rch <b>th</b>em.
- **Metrics**: <b>numb</b>ers <b>samp</b>led <b>ov</b>er <b>ti</b>me (<b>requ</b>ests <b>p</b>er <b>min</b>ute, <b>err</b>or <b>cou</b>nt, CPU %). <b>Che</b>ap <b>t</b>o <b>cha</b>rt <b>a</b>nd <b>ala</b>rm <b>o</b>n; <b>th</b>ey <b>te</b>ll <b>y</b>ou *<b>th</b>at* <b>somet</b>hing <b>i</b>s <b>wro</b>ng.
- **Traces**: <b>t</b>he <b>pa</b>th <b>o</b>f **one request** <b>thro</b>ugh <b>ma</b>ny <b>serv</b>ices, <b>wi</b>th <b>t</b>he <b>ti</b>me <b>spe</b>nt <b>i</b>n <b>ea</b>ch <b>st</b>ep. <b>Th</b>ey <b>te</b>ll <b>y</b>ou *<b>whe</b>re* <b>i</b>t <b>we</b>nt <b>wro</b>ng.

AWS's <b>serv</b>ice <b>f</b>or <b>lo</b>gs <b>a</b>nd <b>metr</b>ics <b>i</b>s **Amazon CloudWatch**; <b>f</b>or <b>tra</b>ces <b>i</b>t <b>i</b>s **AWS X-Ray**; **CloudTrail** <b>reco</b>rds <b>w</b>ho <b>cal</b>led <b>whi</b>ch AWS API (<b>a</b>n <b>aud</b>it <b>l</b>og). <b>Ro</b>ot <b>cau</b>se <b>anal</b>ysis (RCA) <b>i</b>s <b>t</b>he <b>hab</b>it <b>o</b>f <b>mov</b>ing <b>fr</b>om <b>symp</b>tom (<b>met</b>ric <b>ala</b>rm) → <b>loca</b>tion (<b>tra</b>ce) → <b>det</b>ail (<b>l</b>og <b>li</b>ne) → <b>f</b>ix.

### Debugging code and service integrations (skill 4.1.1) `[also: DOP]`

**First, read the status code.** HTTP <b>sta</b>tus <b>cod</b>es <b>a</b>re <b>thr</b>ee-<b>dig</b>it <b>answ</b>ers: **4xx** = <b>t</b>he *<b>cal</b>ler* <b>d</b>id <b>somet</b>hing <b>wro</b>ng (<b>b</b>ad <b>inp</b>ut, <b>n</b>o <b>permi</b>ssion, <b>t</b>oo <b>ma</b>ny <b>requ</b>ests); **5xx** = <b>t</b>he *<b>ser</b>ver/<b>back</b>end* <b>fai</b>led. **502** <b>B</b>ad <b>Gate</b>way = <b>t</b>he <b>gate</b>way <b>g</b>ot <b>a</b>n <b>inva</b>lid <b>resp</b>onse <b>fr</b>om <b>t</b>he <b>back</b>end; **504** <b>Gate</b>way <b>Time</b>out = <b>t</b>he <b>back</b>end <b>to</b>ok <b>t</b>oo <b>lo</b>ng; **403** <b>Forbi</b>dden = <b>n</b>ot <b>permi</b>tted; **429** <b>T</b>oo <b>Ma</b>ny <b>Requ</b>ests = <b>throt</b>tled. <b>Know</b>ing <b>whi</b>ch <b>si</b>de <b>fai</b>led <b>hal</b>ves <b>t</b>he <b>sea</b>rch.

**Common integration failures and where they show up:**

| <b>Symp</b>tom | <b>Lik</b>ely <b>cau</b>se | <b>Whe</b>re <b>t</b>o <b>lo</b>ok / <b>f</b>ix |
|---|---|---|
| <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>face (API) <b>Gate</b>way **502** | <b>Lam</b>bda <b>pro</b>xy <b>resp</b>onse <b>malfo</b>rmed (<b>n</b>o `statusCode`, `body` <b>n</b>ot <b>a</b> <b>str</b>ing), <b>func</b>tion <b>err</b>or/<b>excep</b>tion, <b>unhan</b>dled <b>prom</b>ise | <b>Lam</b>bda <b>lo</b>gs, API <b>Gate</b>way <b>execu</b>tion <b>lo</b>gs; <b>ret</b>urn <b>pro</b>per <b>for</b>mat |
| API <b>Gate</b>way **504** | <b>Integr</b>ation <b>exce</b>eded **29 s** <b>time</b>out | <b>Opti</b>mize, <b>g</b>o <b>asy</b>nc (SQS/<b>St</b>ep <b>Funct</b>ions), <b>str</b>eam, <b>o</b>r <b>rai</b>se <b>time</b>out (<b>Represen</b>tational <b>Sta</b>te <b>Tran</b>sfer [REST] <b>regi</b>onal) |
| API <b>Gate</b>way **403** | <b>Miss</b>ing <b>au</b>th/<b>wro</b>ng <b>autho</b>rizer, <b>reso</b>urce <b>pol</b>icy, <b>W</b>eb <b>Applic</b>ation <b>Fire</b>wall (WAF) <b>blo</b>ck, <b>call</b>ing <b>wro</b>ng <b>sta</b>ge/<b>pa</b>th (`Missing Authentication Token` <b>f</b>or <b>n</b>on-<b>exis</b>tent <b>rou</b>te), <b>priv</b>ate API <b>with</b>out <b>endp</b>oint | <b>Acc</b>ess <b>lo</b>gs, <b>autho</b>rizer <b>con</b>fig |
| API <b>Gate</b>way **429** | <b>Throt</b>tling (<b>acco</b>unt/<b>sta</b>ge/<b>usa</b>ge <b>pl</b>an) | <b>Rai</b>se <b>lim</b>its, <b>back</b>off, <b>cach</b>ing |
| API <b>Gate</b>way **500** <b>wi</b>th <b>Lam</b>bda <b>autho</b>rizer | <b>Autho</b>rizer <b>err</b>or <b>o</b>r <b>b</b>ad <b>pol</b>icy <b>docu</b>ment | <b>Autho</b>rizer <b>lo</b>gs |
| <b>Lam</b>bda `Task timed out after N seconds` | <b>Time</b>out <b>t</b>oo <b>l</b>ow, <b>sl</b>ow <b>downs</b>tream <b>ca</b>ll, <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud (VPC) <b>func</b>tion <b>with</b>out NAT/<b>endp</b>oint <b>hang</b>ing <b>o</b>n AWS API <b>cal</b>ls | <b>Rai</b>se <b>time</b>out, <b>s</b>et <b>Soft</b>ware <b>Develo</b>pment <b>K</b>it (SDK) <b>time</b>outs, <b>a</b>dd VPC <b>endp</b>oint/NAT |
| <b>Lam</b>bda `Runtime exited` / <b>o</b>ut <b>o</b>f <b>mem</b>ory (`Max Memory Used` = <b>confi</b>gured) | <b>Mem</b>ory <b>t</b>oo <b>l</b>ow, <b>le</b>ak | <b>Rai</b>se <b>mem</b>ory, <b>f</b>ix <b>co</b>de |
| <b>Lam</b>bda `TooManyRequestsException` (429) | <b>Concur</b>rency <b>lim</b>it (<b>acco</b>unt <b>o</b>r <b>rese</b>rved) | <b>Quo</b>ta <b>incr</b>ease, <b>rese</b>rved/<b>provis</b>ioned <b>concur</b>rency, <b>smo</b>oth <b>wi</b>th SQS |
| <b>Lam</b>bda `AccessDeniedException` <b>call</b>ing <b>a</b> <b>serv</b>ice | **Execution role** <b>miss</b>ing <b>permi</b>ssion <b>o</b>r <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice (KMS) <b>k</b>ey <b>pol</b>icy | <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement (IAM), CloudTrail `errorCode` |
| <b>Eve</b>nt <b>sou</b>rce <b>doe</b>sn't <b>trig</b>ger <b>func</b>tion | <b>Miss</b>ing **resource-based policy** (S3/SNS/EventBridge), <b>disa</b>bled <b>Eve</b>nt <b>Sou</b>rce <b>Mapp</b>ing (ESM), <b>fil</b>ter <b>crit</b>eria <b>mism</b>atch, ESM <b>ro</b>le <b>c</b>an't <b>re</b>ad <b>sou</b>rce | <b>Lam</b>bda <b>permis</b>sions, ESM <b>sta</b>te |
| SQS <b>mess</b>ages <b>reproc</b>essed / <b>i</b>n <b>De</b>ad-<b>Let</b>ter <b>Que</b>ue (DLQ) | <b>Visib</b>ility <b>time</b>out < <b>proce</b>ssing <b>ti</b>me, <b>func</b>tion <b>err</b>ors, <b>bat</b>ch <b>parti</b>ally <b>fai</b>led <b>with</b>out <b>part</b>ial <b>bat</b>ch <b>resp</b>onse | <b>Visib</b>ility ≥ 6× <b>time</b>out, `ReportBatchItemFailures`, <b>idempo</b>tency |
| <b>Kine</b>sis/DynamoDB <b>str</b>eam <b>stu</b>ck | <b>Poi</b>son <b>rec</b>ord <b>retr</b>ied <b>fore</b>ver | <b>Bis</b>ect, <b>m</b>ax <b>retr</b>ies/<b>a</b>ge, <b>o</b>n-<b>fail</b>ure <b>destin</b>ation; `IteratorAge` |
| DynamoDB `ProvisionedThroughputExceededException` | <b>H</b>ot <b>parti</b>tion, <b>l</b>ow <b>capa</b>city, <b>Glo</b>bal <b>Secon</b>dary <b>Ind</b>ex (GSI) <b>throt</b>tling | <b>O</b>n-<b>dem</b>and/<b>au</b>to <b>scal</b>ing, <b>bet</b>ter <b>ke</b>ys, <b>back</b>off |
| DynamoDB `ValidationException` | <b>Rese</b>rved <b>wor</b>ds <b>with</b>out `ExpressionAttributeNames`, <b>wro</b>ng <b>k</b>ey <b>typ</b>es, <b>miss</b>ing <b>k</b>ey <b>attri</b>butes, <b>it</b>em > 400 KB | <b>F</b>ix <b>expres</b>sions/<b>typ</b>es |
| `ConditionalCheckFailedException` | <b>Condi</b>tion <b>fal</b>se (<b>expe</b>cted <b>i</b>n <b>optim</b>istic <b>lock</b>ing) | <b>Han</b>dle, <b>r</b>e-<b>re</b>ad, <b>ret</b>ry |
| <b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice (S3) `AccessDenied` <b>o</b>n GetObject | IAM/<b>buc</b>ket <b>pol</b>icy, KMS <b>k</b>ey <b>permi</b>ssion, <b>obj</b>ect <b>own</b>ed <b>b</b>y <b>anot</b>her <b>acco</b>unt, <b>presi</b>gned <b>Unif</b>orm <b>Reso</b>urce <b>Loca</b>tor (URL) <b>expi</b>red/<b>cre</b>ds <b>expi</b>red | <b>Poli</b>cies, <b>Obj</b>ect <b>Owner</b>ship |
| S3 `SignatureDoesNotMatch` | <b>Wro</b>ng <b>sec</b>ret, <b>clo</b>ck <b>sk</b>ew, <b>modi</b>fied URL/<b>head</b>ers | <b>Sy</b>nc <b>clo</b>ck, <b>r</b>e-<b>si</b>gn |
| <b>Cro</b>ss-<b>Ori</b>gin <b>Reso</b>urce <b>Shar</b>ing (CORS) <b>err</b>or <b>i</b>n <b>brow</b>ser | <b>Miss</b>ing `Access-Control-Allow-*` <b>head</b>ers (<b>Lam</b>bda <b>pro</b>xy <b>mu</b>st <b>a</b>dd <b>th</b>em), OPTIONS <b>n</b>ot <b>hand</b>led, S3 <b>buc</b>ket CORS <b>con</b>fig | <b>Confi</b>gure CORS |
| <b>St</b>ep <b>Funct</b>ions `States.TaskFailed` / `States.Timeout` | <b>Ta</b>sk <b>err</b>or, <b>miss</b>ing IAM <b>permi</b>ssion <b>f</b>or <b>t</b>he <b>sta</b>te <b>mach</b>ine <b>ro</b>le, <b>time</b>out | <b>Execu</b>tion <b>hist</b>ory (<b>inp</b>ut/<b>out</b>put <b>p</b>er <b>sta</b>te), <b>Ret</b>ry/<b>Cat</b>ch |
| <b>Cogn</b>ito `NotAuthorizedException` | <b>Wro</b>ng <b>pass</b>word/<b>expi</b>red <b>refr</b>esh <b>tok</b>en/<b>a</b>pp <b>cli</b>ent <b>sett</b>ings | <b>Tok</b>en <b>hand</b>ling |
| <b>Bedr</b>ock `ThrottlingException` / `ValidationException` / `AccessDeniedException` | <b>Tok</b>en/<b>requ</b>est <b>quo</b>tas; <b>wro</b>ng <b>requ</b>est <b>bo</b>dy <b>o</b>r <b>mod</b>el ID; <b>mod</b>el <b>acc</b>ess <b>n</b>ot <b>gran</b>ted <b>o</b>r IAM <b>miss</b>ing | <b>Back</b>off, <b>infer</b>ence <b>prof</b>iles; <b>che</b>ck <b>mod</b>el ID/<b>reg</b>ion; <b>ena</b>ble <b>acc</b>ess |

**How to read the patterns.**
- **Timeouts that hang** <b>oft</b>en <b>me</b>an <b>a</b> <b>netw</b>ork <b>pa</b>th <b>i</b>s <b>miss</b>ing: <b>a</b> <b>Lam</b>bda <b>ins</b>ide <b>a</b> VPC <b>h</b>as <b>n</b>o <b>inte</b>rnet, <b>s</b>o <b>a</b> <b>ca</b>ll <b>t</b>o <b>a</b>n AWS API <b>o</b>r <b>thi</b>rd-<b>par</b>ty <b>serv</b>ice <b>ju</b>st <b>wai</b>ts <b>unt</b>il <b>t</b>he <b>time</b>out. <b>A</b>dd <b>a</b> NAT <b>gate</b>way <b>o</b>r VPC <b>endp</b>oint.
- **"Out of memory"** <b>sho</b>ws <b>i</b>n <b>t</b>he <b>Lam</b>bda `REPORT` <b>li</b>ne <b>a</b>s `Max Memory Used` <b>equ</b>al <b>t</b>o <b>t</b>he <b>confi</b>gured <b>mem</b>ory.
- **Event source doesn't trigger** <b>i</b>s <b>alm</b>ost <b>alw</b>ays <b>a</b> **permission** (<b>t</b>he <b>sou</b>rce <b>m</b>ay <b>n</b>ot <b>inv</b>oke <b>t</b>he <b>func</b>tion) <b>o</b>r <b>a</b> **filter/disabled mapping** <b>prob</b>lem, <b>n</b>ot <b>a</b> <b>co</b>de <b>b</b>ug.
- **Messages processed twice or landing in the DLQ** = <b>visib</b>ility <b>time</b>out <b>shor</b>ter <b>th</b>an <b>proce</b>ssing <b>ti</b>me, <b>o</b>r <b>o</b>ne <b>b</b>ad <b>mess</b>age <b>fail</b>ing <b>t</b>he <b>who</b>le <b>bat</b>ch.
- **Stream stuck** = <b>o</b>ne "<b>poi</b>son" <b>rec</b>ord <b>i</b>s <b>retr</b>ied <b>fore</b>ver <b>beca</b>use <b>stre</b>ams <b>mu</b>st <b>pres</b>erve <b>ord</b>er.
- **`AccessDenied` family**: <b>iden</b>tify *<b>whi</b>ch* <b>princ</b>ipal <b>ma</b>de <b>t</b>he <b>ca</b>ll (<b>execu</b>tion <b>ro</b>le <b>v</b>s <b>reso</b>urce <b>pol</b>icy <b>v</b>s KMS <b>k</b>ey <b>pol</b>icy) <b>a</b>nd <b>lo</b>ok <b>f</b>or <b>t</b>he <b>den</b>ied <b>act</b>ion <b>i</b>n **CloudTrail** (`errorCode`).

**Debugging techniques.**
- <b>Repro</b>duce <b>wi</b>th <b>t</b>he <b>sa</b>me **test event**; <b>r</b>un <b>loca</b>lly (`sam local invoke`, <b>debu</b>gger <b>att</b>ach <b>wi</b>th `-d` <b>po</b>rt, <b>Integ</b>rated <b>Develo</b>pment <b>Enviro</b>nment [IDE] <b>tool</b>kits).
- <b>A</b>dd **structured logs with request IDs**; <b>che</b>ck **CloudTrail** <b>f</b>or <b>den</b>ied API <b>cal</b>ls; <b>u</b>se **X-Ray** <b>serv</b>ice <b>m</b>ap/<b>tra</b>ce <b>timel</b>ines; <b>te</b>st IAM <b>wi</b>th <b>t</b>he **policy simulator**; <b>u</b>se <b>t</b>he API <b>Gate</b>way **console test**.
- <b>St</b>ep <b>Funct</b>ions: **execution event history** <b>a</b>nd **redrive** (<b>rest</b>art <b>a</b> <b>fai</b>led <b>execu</b>tion <b>fr</b>om <b>t</b>he <b>fai</b>led <b>sta</b>te). EventBridge **sandbox** <b>t</b>o <b>te</b>st <b>patt</b>erns. <b>Insp</b>ect <b>mess</b>ages <b>i</b>n <b>a</b>n SQS DLQ.

**Exam traps**
- "API <b>retu</b>rns 502 <b>on</b>ly <b>thro</b>ugh API <b>Gate</b>way" → <b>pro</b>xy <b>resp</b>onse <b>for</b>mat.
- "<b>Func</b>tion <b>tim</b>es <b>o</b>ut <b>on</b>ly <b>ins</b>ide <b>t</b>he VPC" → NAT/<b>endp</b>oint.
- "<b>Func</b>tion <b>nev</b>er <b>trig</b>gers <b>fr</b>om S3/SNS" → <b>reso</b>urce-<b>bas</b>ed <b>pol</b>icy.

### Interpreting metrics, logs and traces (skill 4.1.2) `[also: DOP]`

**The Lambda `REPORT` line.** <b>A</b>t <b>t</b>he <b>e</b>nd <b>o</b>f <b>eve</b>ry <b>invoc</b>ation <b>Lam</b>bda <b>wri</b>tes <b>a</b> <b>l</b>og <b>li</b>ne <b>wi</b>th `Duration`, `Billed Duration`, `Memory Size`, **`Max Memory Used`** (<b>clo</b>se <b>t</b>o <b>Mem</b>ory <b>Si</b>ze → <b>rai</b>se <b>mem</b>ory), **`Init Duration`** (<b>pres</b>ent **only on cold starts**; <b>t</b>he <b>ti</b>me <b>t</b>o <b>s</b>et <b>u</b>p <b>a</b> <b>n</b>ew <b>enviro</b>nment), <b>a</b>nd `XRAY TraceId`. `START`/`END` <b>lin</b>es <b>car</b>ry <b>t</b>he **RequestId** <b>f</b>or <b>correl</b>ating.

**Key metrics by service.**
- **Lambda**: `Invocations`, `Errors` (<b>func</b>tion <b>err</b>ors), `Throttles`, `Duration` (<b>wat</b>ch **p99**: <b>t</b>he <b>val</b>ue 99% <b>o</b>f <b>requ</b>ests <b>a</b>re <b>fas</b>ter <b>th</b>an, <b>whi</b>ch <b>reve</b>als <b>t</b>he <b>sl</b>ow <b>ta</b>il <b>th</b>at <b>aver</b>ages <b>hi</b>de), `ConcurrentExecutions`, `UnreservedConcurrentExecutions`, `ProvisionedConcurrencySpilloverInvocations` (<b>provis</b>ioned <b>capa</b>city <b>exce</b>eded → <b>co</b>ld <b>sta</b>rts), `IteratorAge` (<b>str</b>eam <b>l</b>ag), `AsyncEventAge`, `AsyncEventsDropped`, `DeadLetterErrors`, `DestinationDeliveryFailures`, `RecursiveInvocationsDropped`.
- **API Gateway**: `Count`, `4XXError`, `5XXError`, **`Latency`** (<b>e</b>nd-<b>t</b>o-<b>e</b>nd) <b>v</b>s **`IntegrationLatency`** (<b>back</b>end <b>on</b>ly). <b>I</b>f `Latency` <b>i</b>s <b>mu</b>ch <b>lar</b>ger <b>th</b>an `IntegrationLatency`, <b>t</b>he <b>over</b>head <b>i</b>s <b>ins</b>ide API <b>Gate</b>way (<b>author</b>izers, <b>mapp</b>ing <b>templ</b>ates, <b>autho</b>rizer <b>co</b>ld <b>sta</b>rt). <b>Al</b>so `CacheHitCount`/`CacheMissCount`.
- **SQS**: `ApproximateAgeOfOldestMessage` (<b>consu</b>mers <b>fall</b>ing <b>beh</b>ind), `ApproximateNumberOfMessagesVisible` / `NotVisible` (<b>wait</b>ing <b>v</b>s <b>i</b>n <b>fli</b>ght), `NumberOfEmptyReceives` (<b>a</b> <b>hi</b>nt <b>t</b>o <b>u</b>se <b>lo</b>ng <b>poll</b>ing).
- **DynamoDB**: `ConsumedRead/WriteCapacityUnits`, `ThrottledRequests`, `ReadThrottleEvents`/`WriteThrottleEvents`, `SuccessfulRequestLatency`, `SystemErrors`, `UserErrors`; **Contributor Insights** <b>fin</b>ds <b>h</b>ot <b>ke</b>ys.
- **Application Load Balancer (ALB)**: `TargetResponseTime`, `HTTPCode_Target_5XX_Count` (<b>yo</b>ur <b>a</b>pp's <b>err</b>ors) <b>v</b>s `HTTPCode_ELB_5XX_Count` (<b>t</b>he <b>lo</b>ad <b>bala</b>ncer <b>its</b>elf, <b>e</b>.<b>g</b>. <b>n</b>o <b>heal</b>thy <b>targ</b>ets), `UnHealthyHostCount`.

**X-Ray traces, explained.** <b>A</b> **trace** <b>foll</b>ows <b>o</b>ne <b>requ</b>est. <b>I</b>t <b>i</b>s <b>ma</b>de <b>o</b>f **segments** (<b>o</b>ne <b>p</b>er <b>serv</b>ice <b>th</b>at <b>hand</b>led <b>i</b>t) <b>a</b>nd **subsegments** (<b>t</b>he <b>downs</b>tream <b>cal</b>ls <b>ins</b>ide <b>i</b>t: DynamoDB, <b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol [HTTP] <b>cal</b>ls, <b>Struc</b>tured <b>Que</b>ry <b>Lang</b>uage [SQL] <b>quer</b>ies).
- **Annotations** <b>a</b>re **indexed** <b>k</b>ey-<b>val</b>ues <b>y</b>ou <b>c</b>an **filter** <b>o</b>n (<b>e</b>.<b>g</b>. `customer_tier`); **metadata** <b>i</b>s <b>ext</b>ra <b>det</b>ail <b>th</b>at <b>i</b>s **not indexed**.
- <b>Prob</b>lem <b>mark</b>ers: **errors** (4xx), **faults** (5xx), **throttles** (429).
- <b>T</b>he **service map** <b>sho</b>ws <b>ea</b>ch <b>serv</b>ice <b>a</b>s <b>a</b> <b>no</b>de <b>wi</b>th <b>late</b>ncy <b>a</b>nd <b>err</b>or <b>rat</b>es; <b>t</b>he **trace timeline** <b>sho</b>ws <b>whe</b>re <b>ti</b>me <b>w</b>as <b>spe</b>nt <b>ins</b>ide <b>o</b>ne <b>requ</b>est.
- **Filter expressions**: `service("api") AND responsetime > 2`, `annotation.customer_tier = "gold"`. **Insights** <b>automat</b>ically <b>det</b>ect <b>anoma</b>lies.

**Correlation.** <b>P</b>ut <b>t</b>he <b>sa</b>me <b>requ</b>est ID/<b>tra</b>ce ID <b>in</b>to <b>lo</b>gs <b>a</b>nd <b>tra</b>ces <b>s</b>o <b>y</b>ou <b>c</b>an <b>ju</b>mp <b>betw</b>een <b>th</b>em. CloudWatch **ServiceLens** / **Application Signals** <b>comb</b>ine <b>metr</b>ics, <b>lo</b>gs <b>a</b>nd <b>tra</b>ces <b>p</b>er <b>serv</b>ice <b>a</b>nd <b>a</b>dd **Service Level Objectives (SLOs)** (<b>targ</b>ets <b>su</b>ch <b>a</b>s "99.9% <b>o</b>f <b>requ</b>ests <b>und</b>er 500 <b>m</b>s").

**Exam traps**
- "<b>Lam</b>bda <b>somet</b>imes <b>sl</b>ow <b>o</b>n <b>fir</b>st <b>ca</b>ll" → `Init Duration` = **cold start** → <b>provis</b>ioned <b>concur</b>rency / SnapStart / <b>smal</b>ler <b>pack</b>age.
- "<b>Whi</b>ch <b>downs</b>tream <b>ca</b>ll <b>i</b>s <b>sl</b>ow?" → **X-Ray subsegments/timeline**.
- "API <b>sl</b>ow <b>b</b>ut <b>Lam</b>bda <b>fa</b>st" → <b>comp</b>are `Latency` <b>v</b>s `IntegrationLatency`.
- "<b>Fil</b>ter <b>tra</b>ces <b>b</b>y <b>cust</b>omer ID" → **annotation**.

### Querying logs (skill 4.1.3) `[also: DOP]`

**CloudWatch Logs.** <b>Lo</b>gs <b>fr</b>om <b>Lam</b>bda, <b>conta</b>iners <b>a</b>nd <b>serv</b>ers <b>a</b>re <b>sto</b>red <b>i</b>n **log groups** (<b>o</b>ne <b>p</b>er <b>applic</b>ation/<b>func</b>tion) <b>ma</b>de <b>o</b>f **log streams** (<b>o</b>ne <b>p</b>er <b>sou</b>rce <b>inst</b>ance). **CloudWatch Logs Insights** <b>i</b>s <b>t</b>he <b>bui</b>lt-<b>i</b>n <b>que</b>ry <b>to</b>ol: <b>a</b> <b>pipe</b>line <b>o</b>f <b>comm</b>ands, <b>ea</b>ch <b>feed</b>ing <b>t</b>he <b>ne</b>xt.

```
fields @timestamp, @message, @requestId
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50
```

- **Commands**: `fields`, `filter` (`like`, `=`, <b>reg</b>ex, `in`), `stats` (`count()`, `avg()`, `max()`, `pct(@duration, 99)`, `by bin(5m)` <b>t</b>o <b>gro</b>up <b>in</b>to <b>ti</b>me <b>buck</b>ets), `sort`, `limit`, `parse` (<b>extr</b>act <b>fie</b>lds <b>fr</b>om <b>pla</b>in <b>te</b>xt <b>wi</b>th <b>gl</b>ob <b>o</b>r <b>reg</b>ex), `dedup`, `display`, `unmask` (<b>wi</b>th <b>permi</b>ssion).
- JavaScript <b>Obj</b>ect <b>Nota</b>tion (JSON) <b>l</b>og <b>fie</b>lds <b>a</b>re **auto-discovered**: `filter level = "ERROR" and orderId = "123"`. <b>Th</b>is <b>i</b>s <b>w</b>hy <b>struc</b>tured <b>logg</b>ing <b>pa</b>ys <b>o</b>ff.
- **Lambda cold-start/memory report**: `filter @type = "REPORT" | stats max(@maxMemoryUsed), avg(@duration), count(@initDuration) as coldStarts by bin(1h)`.
- <b>Que</b>ry **multiple log groups** (<b>o</b>r <b>b</b>y <b>pre</b>fix), <b>sa</b>ve <b>quer</b>ies, <b>a</b>dd <b>resu</b>lts <b>t</b>o <b>dashb</b>oards; <b>natu</b>ral-<b>lang</b>uage <b>que</b>ry <b>gener</b>ation; OpenSearch <b>Pip</b>ed <b>Proce</b>ssing <b>Lang</b>uage (PPL)/SQL <b>que</b>ry <b>langu</b>ages <b>a</b>re <b>al</b>so <b>suppo</b>rted.

**Filter patterns** (`aws logs filter-log-events --filter-pattern`): <b>pla</b>in <b>ter</b>ms (`ERROR`), JSON (`{ $.level = "ERROR" && $.latency > 500 }`), <b>spa</b>ce-<b>delim</b>ited. <b>T</b>he <b>sa</b>me <b>syn</b>tax <b>dri</b>ves **metric filters** <b>a</b>nd **subscription filters**.

**More tools.** **Live Tail** (<b>wat</b>ch <b>lo</b>gs <b>i</b>n <b>re</b>al <b>ti</b>me); `sam logs --tail`; **CloudTrail Lake** SQL <b>a</b>nd **Athena** <b>f</b>or <b>lo</b>gs <b>sto</b>red <b>i</b>n S3 (ALB <b>acc</b>ess <b>lo</b>gs, CloudTrail, VPC <b>Fl</b>ow <b>Lo</b>gs).

**Exam traps**
- "<b>Fi</b>nd <b>a</b>ll <b>requ</b>ests <b>f</b>or <b>ord</b>er 123 <b>acr</b>oss <b>serv</b>ices" → <b>Lo</b>gs <b>Insi</b>ghts <b>wi</b>th <b>a</b> **structured JSON field filter** (<b>mult</b>iple <b>l</b>og <b>gro</b>ups).
- "<b>Cou</b>nt <b>err</b>ors <b>p</b>er 5 <b>minu</b>tes" → `stats count() by bin(5m)`.
- "p99 <b>dura</b>tion <b>o</b>f <b>Lam</b>bda" → `pct(@duration, 99)`.

### Troubleshooting deployment failures from output logs (skill 4.1.4) `[also: DOP]`

**The principle.** <b>Eve</b>ry <b>deplo</b>yment <b>to</b>ol <b>reco</b>rds *<b>whi</b>ch <b>st</b>ep* <b>fai</b>led <b>a</b>nd *<b>w</b>hy*. <b>Fi</b>nd <b>t</b>he **first** <b>fail</b>ure (<b>lat</b>er <b>on</b>es <b>a</b>re <b>usua</b>lly <b>conseq</b>uences) <b>a</b>nd <b>re</b>ad <b>i</b>ts <b>mess</b>age.

| <b>To</b>ol | <b>Whe</b>re <b>t</b>he <b>lo</b>gs <b>a</b>re | <b>Typi</b>cal <b>fail</b>ures |
|---|---|---|
| **CloudFormation / Serverless Application Model (SAM) / Cloud Development Kit (CDK)** | **Stack events** (<b>fir</b>st `CREATE_FAILED`/`UPDATE_FAILED` <b>rea</b>son), `sam deploy`/`cdk deploy` <b>out</b>put, CloudTrail | <b>Miss</b>ing <b>capabi</b>lities (`CAPABILITY_IAM/NAMED_IAM/AUTO_EXPAND`), IAM <b>permis</b>sions/`iam:PassRole`, <b>reso</b>urce <b>na</b>me <b>colli</b>sions, <b>inva</b>lid <b>prop</b>erty <b>val</b>ues, <b>lim</b>its, <b>cus</b>tom <b>reso</b>urce <b>time</b>outs, `UPDATE_ROLLBACK_FAILED` (→ <b>cont</b>inue <b>roll</b>back), CDK <b>n</b>ot **bootstrapped**, S3 <b>arti</b>fact <b>buc</b>ket <b>acc</b>ess |
| **CodeBuild** | <b>Bui</b>ld <b>lo</b>gs <b>i</b>n **CloudWatch Logs**/S3, <b>pha</b>se <b>deta</b>ils <b>i</b>n <b>cons</b>ole (`DOWNLOAD_SOURCE`, `INSTALL`, `PRE_BUILD`, `BUILD`, `POST_BUILD`, `UPLOAD_ARTIFACTS`) | <b>Comm</b>and <b>n</b>on-<b>ze</b>ro <b>ex</b>it, <b>miss</b>ing <b>permis</b>sions (<b>Elas</b>tic <b>Conta</b>iner <b>Regi</b>stry [ECR] <b>pu</b>sh, S3, <b>Secr</b>ets <b>Mana</b>ger), <b>Doc</b>ker <b>with</b>out **privileged mode**, VPC <b>bui</b>ld <b>with</b>out <b>Netw</b>ork <b>Addr</b>ess <b>Transl</b>ation (NAT), <b>wro</b>ng `runtime-versions`, <b>build</b>spec YAML <b>A</b>in't <b>Mar</b>kup <b>Lang</b>uage (YAML) <b>err</b>ors, <b>time</b>outs |
| **CodeDeploy** | <b>Deplo</b>yment <b>eve</b>nts <b>p</b>er <b>lifec</b>ycle <b>ho</b>ok <b>i</b>n <b>cons</b>ole; <b>inst</b>ance <b>lo</b>gs `/opt/codedeploy-agent/deployment-root/deployment-logs/codedeploy-agent-deployments.log`; <b>Lam</b>bda <b>ho</b>ok <b>func</b>tion <b>lo</b>gs | <b>Age</b>nt <b>n</b>ot <b>runn</b>ing, <b>inst</b>ance <b>prof</b>ile <b>c</b>an't <b>re</b>ad <b>revi</b>sion, <b>ho</b>ok <b>scr</b>ipt <b>err</b>or/<b>time</b>out, <b>hea</b>lth <b>che</b>cks <b>fail</b>ing, `ApplicationStop` <b>fail</b>ure <b>fr</b>om <b>o</b>ld <b>revi</b>sion, <b>ala</b>rms <b>trigg</b>ering <b>roll</b>back |
| **CodePipeline** | <b>Act</b>ion <b>execu</b>tion <b>deta</b>ils <b>a</b>nd <b>lin</b>ks <b>t</b>o <b>prov</b>ider <b>lo</b>gs | <b>Sou</b>rce <b>conne</b>ction <b>permis</b>sions, <b>arti</b>fact <b>buc</b>ket/KMS <b>acc</b>ess, <b>cro</b>ss-<b>acco</b>unt <b>ro</b>le <b>iss</b>ues |
| **Elastic Container Service (ECS)** | <b>Serv</b>ice **events** <b>t</b>ab (<b>e</b>.<b>g</b>. "<b>una</b>ble <b>t</b>o <b>pla</b>ce <b>a</b> <b>ta</b>sk", "<b>ta</b>sk <b>fai</b>led <b>Elas</b>tic <b>Lo</b>ad <b>Balan</b>cing [ELB] <b>hea</b>lth <b>che</b>cks"), <b>stop</b>ped <b>ta</b>sk **stopped reason** (`CannotPullContainerError`, `ResourceInitializationError` <b>f</b>or <b>secr</b>ets/<b>lo</b>gs, `Essential container exited`, OutOfMemory), <b>conta</b>iner <b>lo</b>gs | ECR <b>pu</b>ll <b>permis</b>sions/<b>netw</b>ork (<b>execu</b>tion <b>ro</b>le, <b>endpo</b>ints/NAT), <b>insuff</b>icient CPU/<b>mem</b>ory, <b>hea</b>lth <b>che</b>ck <b>fail</b>ures, <b>circ</b>uit <b>brea</b>ker <b>roll</b>back |
| **Elastic Beanstalk** | <b>Enviro</b>nment **events**, `eb logs` (<b>inst</b>ance <b>lo</b>gs: `/var/log/eb-engine.log`, `web.stdout.log`), <b>hea</b>lth <b>dashb</b>oard | `.ebextensions` <b>comm</b>and <b>fail</b>ures, <b>depen</b>dency <b>inst</b>all <b>fail</b>ures, <b>hea</b>lth <b>che</b>ck <b>pa</b>th, <b>deplo</b>yment <b>time</b>outs |
| **Lambda deploy** | <b>Comm</b>and <b>Li</b>ne <b>Inter</b>face (CLI)/API <b>err</b>ors | <b>Pack</b>age <b>t</b>oo <b>lar</b>ge (`RequestEntityTooLargeException` / <b>unzi</b>pped > 250 MB), <b>wro</b>ng <b>hand</b>ler (`Runtime.HandlerNotFound` <b>a</b>t <b>inv</b>oke), <b>ima</b>ge <b>n</b>ot <b>i</b>n ECR/<b>ar</b>ch <b>mism</b>atch, `CodeStorageExceededException` (75 GB <b>p</b>er <b>Reg</b>ion <b>co</b>de <b>stor</b>age → <b>del</b>ete <b>o</b>ld <b>vers</b>ions) |
| **Amplify** | <b>Bui</b>ld <b>lo</b>gs <b>p</b>er <b>pha</b>se <b>i</b>n <b>Ampl</b>ify <b>cons</b>ole | `amplify.yml` <b>err</b>ors, <b>e</b>nv <b>va</b>rs <b>miss</b>ing |

**Exam traps**
- "CloudFormation <b>sta</b>ck <b>rol</b>led <b>ba</b>ck; <b>fi</b>nd <b>w</b>hy" → **stack events (first failure)**.
- "ECS <b>tas</b>ks <b>ke</b>ep <b>stop</b>ping <b>wi</b>th `CannotPullContainerError`" → **execution role / ECR endpoints / NAT**.
- "CodeBuild <b>fai</b>ls <b>a</b>t <b>doc</b>ker <b>bui</b>ld" → **privileged mode**.
- "<b>Lam</b>bda <b>dep</b>loy <b>fai</b>ls: <b>co</b>de <b>stor</b>age <b>lim</b>it" → <b>del</b>ete <b>o</b>ld **versions**.

### AI tools for error analysis (skill 4.1.5)

**What it is.** AI <b>assis</b>tants <b>c</b>an <b>re</b>ad <b>err</b>or <b>mess</b>ages, <b>lo</b>gs <b>a</b>nd <b>co</b>de, <b>expl</b>ain <b>wh</b>at <b>we</b>nt <b>wro</b>ng, <b>a</b>nd <b>prop</b>ose <b>a</b> <b>f</b>ix, <b>short</b>ening <b>t</b>he <b>sea</b>rch.

- **Kiro**: <b>pas</b>te <b>sta</b>ck <b>tra</b>ces/<b>lo</b>gs <b>o</b>r <b>l</b>et <b>t</b>he <b>age</b>nt <b>re</b>ad <b>fil</b>es <b>a</b>nd <b>term</b>inal <b>out</b>put. <b>I</b>t <b>expl</b>ains <b>err</b>ors, <b>tra</b>ces <b>th</b>em <b>t</b>o <b>co</b>de, <b>prop</b>oses <b>fix</b>es <b>a</b>s <b>dif</b>fs <b>o</b>r **bugfix specs**, <b>a</b>nd <b>ru</b>ns <b>tes</b>ts <b>t</b>o <b>ver</b>ify. **Model Context Protocol (MCP)** <b>serv</b>ers (<b>e</b>.<b>g</b>. AWS <b>documen</b>tation, CloudWatch) <b>gi</b>ve <b>i</b>t <b>cont</b>ext; **hooks** <b>c</b>an <b>trig</b>ger <b>anal</b>ysis <b>o</b>n <b>te</b>st <b>fail</b>ures.
- **AWS DevOps Agent**: <b>invest</b>igates **production incidents** <b>automat</b>ically <b>fr</b>om <b>ala</b>rms/<b>tick</b>ets. <b>I</b>t <b>corre</b>lates <b>metr</b>ics, <b>lo</b>gs, <b>tra</b>ces <b>a</b>nd <b>rec</b>ent <b>deploy</b>ments <b>t</b>o <b>fi</b>nd **root causes**, <b>prop</b>oses <b>mitiga</b>tions (<b>inclu</b>ding <b>roll</b>back), <b>a</b>nd <b>c</b>an <b>ha</b>nd <b>co</b>de-<b>f</b>ix <b>spe</b>cs <b>t</b>o <b>cod</b>ing <b>age</b>nts.
- **CloudWatch AI-assisted features**: AI-<b>powe</b>red **investigations** <b>o</b>f <b>ala</b>rms/<b>anoma</b>lies (<b>hypot</b>heses <b>wi</b>th <b>suppo</b>rting <b>metr</b>ics/<b>lo</b>gs/<b>tra</b>ces), **natural-language query generation** <b>f</b>or <b>Lo</b>gs <b>Insi</b>ghts/<b>Metr</b>ics <b>Insi</b>ghts, **log anomaly detection** <b>a</b>nd **pattern analysis**, <b>Applic</b>ation <b>Sign</b>als SLO <b>bre</b>ach <b>anal</b>ysis.
- **Amazon Bedrock** <b>i</b>n <b>yo</b>ur <b>o</b>wn <b>tool</b>ing: <b>summa</b>rize <b>err</b>or <b>lo</b>gs, <b>clas</b>sify <b>excep</b>tions, <b>sugg</b>est <b>fix</b>es (<b>e</b>.<b>g</b>. <b>a</b> <b>Lam</b>bda <b>th</b>at <b>anal</b>yzes CodeBuild <b>fail</b>ure <b>lo</b>gs <b>a</b>nd <b>pos</b>ts <b>sugges</b>tions <b>t</b>o <b>t</b>he <b>Pu</b>ll <b>Requ</b>est).

**Exam traps**
- "<b>Devel</b>opers <b>ne</b>ed AI <b>he</b>lp <b>underst</b>anding <b>a</b>n <b>excep</b>tion <b>a</b>nd <b>gener</b>ating <b>a</b> <b>f</b>ix <b>wi</b>th <b>tes</b>ts" → **Kiro**.
- "<b>Spe</b>ed <b>u</b>p <b>ro</b>ot <b>cau</b>se <b>anal</b>ysis <b>o</b>f <b>produ</b>ction <b>incid</b>ents" → **DevOps Agent / CloudWatch investigations**.
- "<b>Wri</b>te <b>a</b> <b>Lo</b>gs <b>Insi</b>ghts <b>que</b>ry <b>fr</b>om <b>a</b> <b>pla</b>in-<b>Engl</b>ish <b>ques</b>tion" → **query generation**.

---

## Task 4.2: Logging, monitoring and observability

### Effective logging (skill 4.2.1) `[also: DOP]`

**What good logging is.** <b>A</b> <b>l</b>og <b>y</b>ou <b>can</b>not <b>sea</b>rch <b>i</b>s <b>noi</b>se. **Structured logging** <b>mea</b>ns <b>ea</b>ch <b>l</b>og <b>ent</b>ry <b>i</b>s <b>a</b> <b>mach</b>ine-<b>read</b>able <b>rec</b>ord (<b>alm</b>ost <b>alw</b>ays **JSON**) <b>wi</b>th <b>consi</b>stent <b>fie</b>lds, <b>inst</b>ead <b>o</b>f <b>a</b> <b>fr</b>ee-<b>te</b>xt <b>sent</b>ence. <b>Comp</b>are `"Order failed for bob"` (<b>ha</b>rd <b>t</b>o <b>fil</b>ter) <b>wi</b>th `{"level":"ERROR","orderId":"123","userId":"u-9","message":"payment declined"}` (<b>filte</b>rable <b>b</b>y <b>a</b>ny <b>fie</b>ld).

- **Recommended fields**: `timestamp`, `level`, `message`, `service`, **`request_id` / `correlation_id`** (<b>o</b>ne ID <b>carr</b>ied <b>acr</b>oss <b>a</b>ll <b>serv</b>ices <b>touc</b>hed <b>b</b>y <b>a</b> <b>requ</b>est, <b>s</b>o <b>y</b>ou <b>c</b>an <b>fol</b>low <b>i</b>t), `trace_id`, `user_id` (<b>a</b>n <b>opa</b>que ID, <b>n</b>ot <b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation [PII]), `action`, `duration_ms`, `error` <b>deta</b>ils. <b>Bene</b>fits: <b>Lo</b>gs <b>Insi</b>ghts <b>au</b>to-<b>disco</b>vers <b>t</b>he <b>fie</b>lds, <b>met</b>ric <b>filt</b>ers <b>c</b>an <b>re</b>ad JSON, <b>cro</b>ss-<b>serv</b>ice <b>correl</b>ation <b>wor</b>ks.
- **Log levels** (DEBUG, INFO, WARN, ERROR) <b>l</b>et <b>y</b>ou <b>cont</b>rol <b>verbo</b>sity: <b>noi</b>sy DEBUG <b>o</b>ff <b>i</b>n <b>produ</b>ction, <b>o</b>n <b>wh</b>en <b>investi</b>gating.
- **Lambda** <b>sen</b>ds <b>lo</b>gs <b>t</b>o CloudWatch <b>Lo</b>gs <b>automat</b>ically (`/aws/lambda/<function>`). <b>Sett</b>ings: **JSON log format** (<b>t</b>he <b>runt</b>ime <b>emi</b>ts <b>struc</b>tured <b>lo</b>gs <b>inclu</b>ding <b>t</b>he <b>requ</b>est ID), **application log level** <b>a</b>nd **system log level** (<b>fil</b>ter DEBUG <b>i</b>n <b>pr</b>od <b>with</b>out <b>co</b>de <b>chan</b>ges), <b>cus</b>tom <b>l</b>og <b>gro</b>up. **Powertools for AWS Lambda** (<b>Pyt</b>hon, TypeScript, <b>Ja</b>va, .NET) <b>i</b>s <b>a</b> <b>hel</b>per <b>libr</b>ary: `Logger` (<b>struc</b>tured <b>lo</b>gs, <b>correl</b>ation IDs, <b>samp</b>ling <b>deb</b>ug <b>lo</b>gs, <b>l</b>og <b>t</b>he <b>inco</b>ming <b>eve</b>nt), `Metrics` (<b>Embe</b>dded <b>Met</b>ric <b>For</b>mat), `Tracer` (<b>X</b>-<b>R</b>ay), <b>pl</b>us <b>idempo</b>tency, <b>bat</b>ch <b>proce</b>ssing, <b>param</b>eters <b>a</b>nd <b>da</b>ta-<b>mask</b>ing <b>utili</b>ties.
- **Containers** <b>l</b>og <b>t</b>o **stdout/stderr**; ECS <b>shi</b>ps <b>th</b>em <b>wi</b>th <b>t</b>he `awslogs` <b>dri</b>ver <b>o</b>r FireLens; <b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice (EKS) <b>us</b>es <b>Flu</b>ent <b>B</b>it.
- **Audit/user-action events** ("<b>w</b>ho <b>d</b>id <b>wh</b>at") <b>a</b>re <b>ke</b>pt <b>sepa</b>rate <b>fr</b>om <b>deb</b>ug <b>lo</b>gs. <b>Nev</b>er <b>l</b>og <b>secr</b>ets <b>o</b>r PII (<b>ma</b>sk <b>th</b>em). **Sample** <b>hi</b>gh-<b>vol</b>ume <b>deb</b>ug <b>lo</b>gs. <b>S</b>et **retention** (<b>lo</b>gs <b>nev</b>er <b>exp</b>ire <b>b</b>y <b>defa</b>ult <b>a</b>nd <b>co</b>st <b>gro</b>ws). <b>Cons</b>ider <b>t</b>he **CloudWatch Logs Infrequent Access** <b>cla</b>ss <b>f</b>or <b>chea</b>per <b>stor</b>age.

**Exam traps**
- "<b>Sea</b>rch <b>lo</b>gs <b>b</b>y <b>ord</b>er ID <b>acr</b>oss <b>serv</b>ices" → **structured JSON with a correlation ID**.
- "<b>Tu</b>rn <b>o</b>n <b>deb</b>ug <b>lo</b>gs <b>i</b>n <b>pr</b>od <b>tempor</b>arily <b>with</b>out <b>redepl</b>oying" → **Lambda log level setting** (<b>o</b>r <b>Power</b>tools <b>e</b>nv <b>v</b>ar).
- "<b>Lo</b>gs <b>cont</b>ain PII" → <b>ma</b>sk/<b>rem</b>ove; <b>da</b>ta <b>prote</b>ction <b>pol</b>icy.

### Emitting custom metrics (skill 4.2.2) `[also: DOP]`

**What it is.** AWS <b>serv</b>ices <b>publ</b>ish <b>the</b>ir <b>o</b>wn <b>metr</b>ics (CPU, <b>invoca</b>tions), <b>b</b>ut <b>on</b>ly *<b>y</b>ou* <b>kn</b>ow <b>busi</b>ness <b>eve</b>nts: <b>ord</b>ers <b>pla</b>ced, <b>paym</b>ents <b>fai</b>led, <b>cac</b>he <b>h</b>it <b>rat</b>io. **Custom metrics** <b>a</b>re <b>numb</b>ers <b>yo</b>ur <b>co</b>de <b>publi</b>shes <b>t</b>o CloudWatch <b>s</b>o <b>y</b>ou <b>c</b>an <b>gra</b>ph <b>a</b>nd <b>ala</b>rm <b>o</b>n <b>th</b>em. <b>A</b> <b>met</b>ric <b>h</b>as <b>a</b> **namespace** (<b>grou</b>ping), <b>a</b> **name**, **dimensions** (<b>lab</b>els <b>su</b>ch <b>a</b>s `service=checkout`, <b>us</b>ed <b>t</b>o <b>sli</b>ce <b>t</b>he <b>da</b>ta) <b>a</b>nd <b>val</b>ues <b>ov</b>er <b>ti</b>me.

<b>Thr</b>ee <b>wa</b>ys <b>t</b>o <b>publ</b>ish:
1. **`PutMetricData` API**: <b>a</b> <b>dir</b>ect <b>ca</b>ll. <b>Param</b>eters: <b>names</b>pace, <b>met</b>ric <b>na</b>me, <b>dimen</b>sions (<b>u</b>p <b>t</b>o 30), <b>val</b>ue <b>o</b>r <b>val</b>ues + <b>cou</b>nts (<b>stati</b>stic <b>se</b>ts), <b>un</b>it, <b>times</b>tamp, `StorageResolution` (60 <b>s</b> <b>stan</b>dard, <b>o</b>r **1 for high resolution**, <b>i</b>.<b>e</b>. <b>p</b>er-<b>sec</b>ond <b>granul</b>arity). <b>Bat</b>ch <b>u</b>p <b>t</b>o 1,000 <b>metr</b>ics <b>p</b>er <b>ca</b>ll. <b>Ea</b>ch <b>ca</b>ll <b>ad</b>ds <b>late</b>ncy <b>a</b>nd API <b>co</b>st (<b>a</b>nd <b>c</b>an <b>b</b>e <b>throt</b>tled).
2. **Embedded Metric Format (EMF)**: <b>wri</b>te <b>o</b>ne JSON **log line** <b>conta</b>ining <b>a</b>n `_aws` <b>meta</b>data <b>blo</b>ck (`CloudWatchMetrics` <b>wi</b>th <b>names</b>pace, <b>dimen</b>sions, <b>metr</b>ics). CloudWatch <b>extr</b>acts <b>t</b>he <b>metr</b>ics <b>fr</b>om <b>t</b>he <b>l</b>og **asynchronously**: **no extra API calls or latency** <b>i</b>n <b>yo</b>ur <b>co</b>de, <b>ide</b>al <b>f</b>or <b>Lam</b>bda/<b>conta</b>iners. <b>Libra</b>ries: <b>Power</b>tools `Metrics`, `aws-embedded-metrics`.
3. **Metric filters** <b>o</b>n <b>lo</b>gs <b>th</b>at <b>alre</b>ady <b>exi</b>st: <b>cou</b>nt `ERROR` <b>lin</b>es <b>o</b>r <b>extr</b>act <b>a</b> <b>late</b>ncy <b>num</b>ber <b>wi</b>th <b>n</b>o <b>co</b>de <b>cha</b>nge (<b>th</b>ey <b>a</b>re **not retroactive**; <b>th</b>ey <b>cou</b>nt <b>on</b>ly <b>n</b>ew <b>l</b>og <b>lin</b>es).

<b>Al</b>so: <b>t</b>he **CloudWatch agent** <b>acce</b>pts StatsD/<b>coll</b>ectd <b>metr</b>ics <b>o</b>n EC2/<b>conta</b>iners; **OpenTelemetry** <b>metr</b>ics <b>fl</b>ow <b>thro</b>ugh <b>t</b>he AWS <b>Dis</b>tro <b>f</b>or OpenTelemetry (ADOT).

**Design tips.** <b>Tra</b>ck <b>busi</b>ness <b>K</b>ey <b>Perfor</b>mance <b>Indic</b>ators (KPIs: <b>ord</b>ers <b>pla</b>ced, <b>paym</b>ent <b>fail</b>ures) <b>a</b>nd <b>late</b>ncy <b>percen</b>tiles. <b>Avo</b>id **high-cardinality dimensions** (<b>li</b>ke <b>us</b>er ID): <b>ea</b>ch <b>uni</b>que <b>combin</b>ation <b>o</b>f <b>dimen</b>sion <b>val</b>ues <b>i</b>s <b>a</b> <b>sepa</b>rate <b>bill</b>able <b>met</b>ric.

**Exam traps**
- "<b>Em</b>it <b>busi</b>ness <b>metr</b>ics <b>fr</b>om <b>Lam</b>bda <b>with</b>out <b>slow</b>ing <b>i</b>t <b>do</b>wn" → **EMF**.
- "<b>Ne</b>ed 1-<b>sec</b>ond <b>granul</b>arity" → **high-resolution** <b>met</b>ric.
- "<b>Met</b>ric <b>fr</b>om <b>exis</b>ting <b>l</b>og <b>lin</b>es <b>with</b>out <b>co</b>de <b>chan</b>ges" → **metric filter**.

### Notification alerts (skill 4.2.3) `[also: DOP]`

**What it is.** <b>Monit</b>oring <b>th</b>at <b>nob</b>ody <b>se</b>es <b>i</b>s <b>usel</b>ess. **Alerts** <b>pu</b>sh <b>a</b> <b>mess</b>age <b>t</b>o <b>peo</b>ple <b>o</b>r <b>autom</b>ation <b>wh</b>en <b>somet</b>hing <b>nee</b>ds <b>atten</b>tion.

- **CloudWatch alarms** <b>wat</b>ch <b>a</b> <b>met</b>ric (<b>o</b>r **metric math**, <b>o</b>r <b>a</b>n **anomaly detection** <b>ba</b>nd) <b>a</b>nd <b>cha</b>nge <b>sta</b>te <b>t</b>o ALARM <b>wh</b>en <b>a</b> <b>thres</b>hold <b>i</b>s <b>brea</b>ched <b>f</b>or <b>M</b> <b>o</b>f <b>N</b> <b>datap</b>oints; <b>y</b>ou <b>dec</b>ide <b>h</b>ow **missing data** <b>i</b>s <b>trea</b>ted. <b>A</b>n <b>ala</b>rm <b>trig</b>gers **SNS** (<b>ema</b>il, SMS, <b>ch</b>at <b>v</b>ia <b>Ama</b>zon <b>Q</b> <b>Devel</b>oper <b>i</b>n <b>ch</b>at <b>applic</b>ations, <b>o</b>r <b>Lam</b>bda). **Composite alarms** <b>comb</b>ine <b>seve</b>ral <b>ala</b>rms <b>t</b>o <b>red</b>uce <b>noi</b>se.
- **Quota limit alerts**: <b>eve</b>ry AWS <b>acco</b>unt <b>h</b>as **service quotas** (<b>lim</b>its <b>li</b>ke <b>Lam</b>bda <b>concur</b>rency). <b>I</b>n **Service Quotas**, <b>cre</b>ate <b>a</b> **CloudWatch alarm on usage** (AWS/<b>Usa</b>ge <b>names</b>pace <b>metr</b>ics, <b>e</b>.<b>g</b>. <b>Lam</b>bda `ConcurrentExecutions` <b>comp</b>ared <b>wi</b>th <b>t</b>he <b>quo</b>ta <b>usi</b>ng `SERVICE_QUOTA()` <b>met</b>ric <b>ma</b>th). <b>Trus</b>ted <b>Advi</b>sor <b>al</b>so <b>che</b>cks <b>serv</b>ice <b>lim</b>its. <b>Ala</b>rm <b>o</b>n `UnreservedConcurrentExecutions`, `Throttles`, API <b>Gate</b>way `429`<b>s</b> <b>a</b>nd DynamoDB <b>throt</b>tles.
- **Deployment completion/failure alerts**: **notification rules** <b>o</b>n CodePipeline/CodeBuild/CodeDeploy (<b>v</b>ia AWS CodeStar <b>Notific</b>ations) → SNS/<b>Sla</b>ck, <b>o</b>r **EventBridge rules** <b>o</b>n `CodePipeline Pipeline Execution State Change`, `CodeBuild Build State Change`, `CodeDeploy Deployment State-change Notification`, `ECS Deployment State Change`, <b>a</b>nd CloudFormation <b>sta</b>ck <b>sta</b>tus <b>eve</b>nts → SNS/<b>Lam</b>bda.
- **Other event sources**: AWS <b>Hea</b>lth (<b>serv</b>ice <b>eve</b>nts, <b>sched</b>uled <b>chan</b>ges), AWS <b>Certif</b>icate <b>Mana</b>ger (ACM) <b>certif</b>icate <b>exp</b>iry, GuardDuty <b>find</b>ings, <b>bud</b>get <b>ale</b>rts (AWS <b>Budg</b>ets → SNS), <b>Bedr</b>ock <b>throt</b>tling <b>ala</b>rms.

**Exam traps**
- "<b>Not</b>ify <b>t</b>he <b>te</b>am <b>wh</b>en <b>a</b> <b>pipe</b>line <b>fai</b>ls" → **notification rule** <b>o</b>r **EventBridge rule → SNS**.
- "<b>Ale</b>rt <b>bef</b>ore <b>hitt</b>ing <b>t</b>he <b>Lam</b>bda <b>concur</b>rency <b>lim</b>it" → **Service Quotas usage alarm**.

### Tracing (skill 4.2.4) `[also: DOP]`

**What it is.** <b>I</b>n <b>a</b> <b>sys</b>tem <b>o</b>f <b>ma</b>ny <b>serv</b>ices (API <b>Gate</b>way → <b>Lam</b>bda → DynamoDB → SQS ...), <b>a</b> <b>lo</b>gs-<b>on</b>ly <b>vi</b>ew <b>can</b>not <b>te</b>ll <b>y</b>ou <b>whe</b>re <b>t</b>he 3 <b>seco</b>nds <b>we</b>nt. **Distributed tracing** <b>ta</b>gs <b>ea</b>ch <b>requ</b>est <b>wi</b>th <b>a</b> **trace ID** <b>a</b>t <b>t</b>he <b>ent</b>ry <b>poi</b>nt <b>a</b>nd <b>reco</b>rds <b>tim</b>ing <b>a</b>t <b>eve</b>ry <b>h</b>op, <b>s</b>o <b>y</b>ou <b>c</b>an <b>s</b>ee <b>t</b>he <b>who</b>le <b>jour</b>ney.

**AWS X-Ray.**
- **Enable it**: <b>Lam</b>bda **active tracing** (<b>a</b> <b>tog</b>gle; <b>t</b>he <b>execu</b>tion <b>ro</b>le <b>nee</b>ds `xray:PutTraceSegments` / `PutTelemetryRecords`, <b>v</b>ia `AWSXRayDaemonWriteAccess`), API <b>Gate</b>way <b>sta</b>ge <b>trac</b>ing, <b>St</b>ep <b>Funct</b>ions <b>trac</b>ing, <b>A</b>pp <b>Run</b>ner, <b>a</b>n <b>Elas</b>tic <b>Beans</b>talk <b>opt</b>ion. <b>O</b>n **EC2/ECS**, <b>r</b>un <b>t</b>he **X-Ray daemon** (<b>list</b>ens <b>o</b>n <b>Us</b>er <b>Data</b>gram <b>Prot</b>ocol [UDP] <b>po</b>rt 2000) <b>o</b>r <b>t</b>he **CloudWatch agent / ADOT collector** <b>a</b>s <b>a</b> <b>side</b>car/<b>dae</b>mon (<b>wi</b>th <b>a</b> <b>ta</b>sk <b>ro</b>le <b>th</b>at <b>h</b>as <b>X</b>-<b>R</b>ay <b>permis</b>sions).
- **Instrument your code**: <b>t</b>he <b>X</b>-<b>R</b>ay SDK <b>patc</b>hes AWS SDK <b>a</b>nd HTTP <b>clie</b>nts <b>s</b>o <b>downs</b>tream <b>cal</b>ls <b>bec</b>ome <b>subseg</b>ments <b>automat</b>ically (`xray_recorder.capture`, `begin_subsegment`; <b>a</b>dd **annotations** <b>a</b>nd **metadata**), <b>o</b>r <b>u</b>se **AWS Distro for OpenTelemetry (ADOT)** / OpenTelemetry SDKs (<b>t</b>he <b>recomm</b>ended <b>direc</b>tion; <b>th</b>ey <b>se</b>nd <b>t</b>o <b>X</b>-<b>R</b>ay/CloudWatch), <b>o</b>r <b>Power</b>tools `Tracer`.
- **Sampling rules** <b>cont</b>rol <b>co</b>st: <b>t</b>he <b>defa</b>ult <b>reco</b>rds 1 <b>requ</b>est <b>p</b>er <b>sec</b>ond <b>pl</b>us 5% <b>o</b>f <b>addit</b>ional <b>requ</b>ests (<b>reser</b>voir + <b>ra</b>te); <b>cus</b>tom <b>rul</b>es <b>b</b>y <b>serv</b>ice/URL/<b>met</b>hod.
- <b>T</b>he **trace header** `X-Amzn-Trace-Id` <b>carr</b>ies <b>t</b>he <b>tra</b>ce <b>cont</b>ext <b>acr</b>oss <b>serv</b>ices (API <b>Gate</b>way <b>a</b>nd ALB <b>a</b>dd <b>i</b>t; SQS/SNS/EventBridge <b>propa</b>gate <b>i</b>t <b>f</b>or <b>lin</b>ked <b>tra</b>ces).
- **Views**: <b>serv</b>ice <b>m</b>ap, <b>tra</b>ces, <b>analy</b>tics. **CloudWatch Application Signals** <b>giv</b>es <b>autom</b>atic <b>serv</b>ice <b>dashb</b>oards <b>a</b>nd SLOs <b>fr</b>om OpenTelemetry <b>instrume</b>ntation; **Transaction Search** <b>inde</b>xes <b>a</b>ll <b>spa</b>ns <b>i</b>n CloudWatch <b>Lo</b>gs.

**Exam traps**
- "<b>Fi</b>nd <b>whi</b>ch <b>serv</b>ice <b>i</b>n <b>a</b> <b>cha</b>in <b>ad</b>ds <b>late</b>ncy" → **X-Ray**.
- "<b>Lam</b>bda <b>tra</b>ces <b>miss</b>ing" → <b>act</b>ive <b>trac</b>ing + **execution role X-Ray permissions**.
- "<b>Tra</b>ces <b>fr</b>om ECS <b>conta</b>iners" → **X-Ray daemon / ADOT sidecar** + <b>ta</b>sk <b>ro</b>le <b>permis</b>sions.
- "<b>Gro</b>up <b>tra</b>ces <b>b</b>y <b>ten</b>ant" → **annotation**.

### Monitoring workload health (skill 4.2.5) `[also: DOP]`

**What a health check is.** <b>A</b> **health check** <b>i</b>s <b>a</b> <b>sma</b>ll <b>ques</b>tion <b>a</b> <b>plat</b>form <b>as</b>ks <b>yo</b>ur <b>a</b>pp <b>o</b>n <b>a</b> <b>sche</b>dule: "<b>a</b>re <b>y</b>ou OK?" <b>T</b>he <b>ans</b>wer <b>le</b>ts <b>t</b>he <b>plat</b>form <b>st</b>op <b>send</b>ing <b>traf</b>fic <b>t</b>o <b>a</b> <b>si</b>ck <b>co</b>py, <b>rest</b>art <b>i</b>t, <b>o</b>r <b>repl</b>ace <b>i</b>t, <b>with</b>out <b>a</b> <b>hum</b>an. <b>T</b>wo <b>flav</b>ors <b>mat</b>ter:
- **Liveness**: "<b>i</b>s <b>t</b>he <b>proc</b>ess <b>ali</b>ve?" <b>I</b>f <b>n</b>ot, **restart** <b>i</b>t.
- **Readiness**: "<b>c</b>an <b>y</b>ou <b>ser</b>ve <b>traf</b>fic <b>rig</b>ht <b>n</b>ow?" (<b>depend</b>encies <b>reach</b>able, <b>wa</b>rm-<b>u</b>p <b>do</b>ne). <b>I</b>f <b>n</b>ot, **stop sending traffic** <b>b</b>ut <b>d</b>o <b>n</b>ot <b>rest</b>art.

<b>Typi</b>cal <b>endpo</b>ints <b>a</b>re `/health` (<b>live</b>ness) <b>a</b>nd `/ready` (<b>readi</b>ness). <b>Ke</b>ep <b>live</b>ness <b>che</b>cks <b>shal</b>low: <b>i</b>f <b>th</b>ey <b>fa</b>il <b>when</b>ever <b>a</b> <b>depen</b>dency <b>i</b>s <b>do</b>wn, <b>eve</b>ry <b>inst</b>ance <b>ge</b>ts <b>resta</b>rted <b>f</b>or <b>n</b>o <b>bene</b>fit.

**Where health checks are used.**
- **Elastic Load Balancing (ELB) target group health checks** (<b>pa</b>th, <b>inte</b>rval, <b>thres</b>holds, <b>succ</b>ess <b>cod</b>es) <b>rou</b>te <b>on</b>ly <b>t</b>o <b>heal</b>thy <b>targ</b>ets. <b>A</b>n <b>Au</b>to <b>Scal</b>ing <b>gro</b>up (ASG) <b>wi</b>th <b>t</b>he ELB <b>hea</b>lth <b>ty</b>pe <b>repl</b>aces <b>unhea</b>lthy <b>insta</b>nces.
- **ECS container health checks** (<b>a</b> `healthCheck` <b>comm</b>and <b>i</b>n <b>t</b>he <b>ta</b>sk <b>defin</b>ition <b>wi</b>th <b>inte</b>rval, <b>retr</b>ies, `startPeriod`) <b>pl</b>us <b>a</b> <b>serv</b>ice <b>hea</b>lth <b>che</b>ck <b>gra</b>ce <b>per</b>iod; <b>a</b>n <b>unhea</b>lthy <b>essen</b>tial <b>conta</b>iner <b>sto</b>ps <b>t</b>he <b>ta</b>sk.
- **Kubernetes probes** <b>o</b>n EKS: **liveness** (<b>rest</b>art <b>t</b>he <b>conta</b>iner), **readiness** (<b>rem</b>ove <b>t</b>he <b>p</b>od <b>fr</b>om <b>Serv</b>ice <b>endpo</b>ints), **startup** (<b>prot</b>ect <b>sl</b>ow <b>star</b>ters), <b>v</b>ia HTTP / <b>Transm</b>ission <b>Cont</b>rol <b>Prot</b>ocol (TCP) / <b>ex</b>ec.
- **Route 53 health checks** <b>dri</b>ve <b>Dom</b>ain <b>Na</b>me <b>Sys</b>tem (DNS) <b>fail</b>over. **API Gateway** <b>hea</b>lth <b>i</b>s <b>watc</b>hed <b>wi</b>th <b>cana</b>ries.
- **CloudWatch Synthetics canaries**: <b>scri</b>pted <b>che</b>cks <b>o</b>f APIs <b>a</b>nd <b>us</b>er-<b>inter</b>face <b>flo</b>ws <b>o</b>n <b>a</b> <b>sche</b>dule, <b>wi</b>th <b>ala</b>rms <b>o</b>n `SuccessPercent`. **CloudWatch RUM** <b>meas</b>ures <b>re</b>al <b>use</b>rs; **Application Signals SLOs**; **Elastic Beanstalk enhanced health**.
- **Lambda** <b>h</b>as <b>n</b>o <b>hea</b>lth <b>endp</b>oint; <b>moni</b>tor `Errors`, `Throttles`, `Duration` <b>a</b>nd DLQ/<b>destin</b>ation <b>fail</b>ures.

**Exam traps**
- "<b>Kuber</b>netes <b>po</b>ds <b>rece</b>ive <b>traf</b>fic <b>bef</b>ore <b>th</b>ey <b>a</b>re <b>rea</b>dy" → **readiness probe**.
- "<b>Conta</b>iner <b>han</b>gs <b>b</b>ut <b>t</b>he <b>proc</b>ess <b>i</b>s <b>ali</b>ve" → **liveness probe / ECS health check**.
- "<b>Contin</b>uously <b>te</b>st <b>t</b>he <b>log</b>in <b>fl</b>ow <b>eve</b>ry 5 <b>minu</b>tes" → **Synthetics canary**.

---

## Task 4.3: Optimize applications

**What optimization means here.** <b>Ma</b>ke <b>t</b>he <b>a</b>pp **faster** (<b>low</b>er <b>late</b>ncy), **cheaper**, <b>a</b>nd <b>ab</b>le <b>t</b>o <b>han</b>dle **more load**. <b>T</b>he <b>stan</b>dard <b>appr</b>oach <b>i</b>s: <b>meas</b>ure <b>fir</b>st (<b>metr</b>ics/<b>tra</b>ces), <b>fi</b>nd <b>t</b>he <b>bottl</b>eneck, <b>cha</b>nge <b>o</b>ne <b>thi</b>ng, <b>meas</b>ure <b>aga</b>in.

### Concurrency (skill 4.3.1) `[also: DOP]`

**What concurrency is.** **Concurrency** <b>i</b>s <b>h</b>ow <b>ma</b>ny <b>requ</b>ests <b>a</b>re <b>bei</b>ng <b>hand</b>led **at the same instant**. <b>I</b>f <b>ea</b>ch <b>requ</b>est <b>tak</b>es 0.5 <b>s</b> <b>a</b>nd 200 <b>arr</b>ive <b>p</b>er <b>sec</b>ond, <b>th</b>en <b>o</b>n <b>aver</b>age 100 <b>a</b>re <b>i</b>n <b>prog</b>ress <b>a</b>t <b>on</b>ce. <b>T</b>oo <b>lit</b>tle <b>concur</b>rency <b>capa</b>city → <b>queu</b>eing <b>a</b>nd <b>throt</b>tling; <b>t</b>oo <b>mu</b>ch → <b>y</b>ou <b>overw</b>helm <b>datab</b>ases <b>a</b>nd <b>p</b>ay <b>mo</b>re.

**Lambda concurrency = requests per second × average duration (seconds).** <b>Exam</b>ple: 200 <b>requ</b>ests <b>p</b>er <b>sec</b>ond (<b>r</b>ps) × 0.5 <b>s</b> = **100 concurrent executions**. <b>Cont</b>rols:
- **Provisioned concurrency**: <b>p</b>re-<b>initia</b>lized <b>enviro</b>nments, <b>n</b>o <b>co</b>ld <b>sta</b>rts; <b>appl</b>ies <b>t</b>o <b>a</b>n <b>ali</b>as/<b>vers</b>ion; <b>c</b>an <b>b</b>e <b>sched</b>uled <b>o</b>r <b>au</b>to <b>sca</b>led.
- **Reserved concurrency**: <b>a</b> <b>guara</b>nteed <b>sli</b>ce <b>th</b>at <b>i</b>s <b>al</b>so <b>a</b> **cap**.
- **Account limit**: <b>defa</b>ult 1,000 (<b>bur</b>st <b>scal</b>ing 1,000 <b>mo</b>re <b>p</b>er 10 <b>s</b> <b>p</b>er <b>func</b>tion).
- **SQS ESM maximum concurrency** <b>a</b>nd **SnapStart** (<b>s</b>ee <b>Dom</b>ain 1).
- <b>Lam</b>bda <b>hand</b>les **one request per execution environment at a time**, <b>s</b>o <b>thre</b>ads <b>ins</b>ide <b>a</b> <b>func</b>tion <b>he</b>lp <b>on</b>ly <b>f</b>or <b>para</b>llel <b>I</b>/<b>O</b> <b>wit</b>hin <b>o</b>ne <b>invoc</b>ation (<b>e</b>.<b>g</b>. <b>fetc</b>hing <b>seve</b>ral S3 <b>obje</b>cts <b>a</b>t <b>on</b>ce <b>wi</b>th <b>asy</b>nc <b>co</b>de <b>o</b>r <b>thre</b>ads).

**EC2 Auto Scaling and ECS service auto scaling** <b>a</b>dd <b>o</b>r <b>rem</b>ove <b>serv</b>ers/<b>tas</b>ks <b>t</b>o <b>mat</b>ch <b>lo</b>ad: **target tracking** (<b>ho</b>ld <b>a</b> <b>met</b>ric <b>su</b>ch <b>a</b>s CPU <b>o</b>r `RequestCountPerTarget` <b>ne</b>ar <b>a</b> <b>tar</b>get), <b>st</b>ep, <b>sched</b>uled, <b>predi</b>ctive <b>scal</b>ing, <b>a</b>nd **warm pools** (<b>p</b>re-<b>initia</b>lized <b>spa</b>re <b>insta</b>nces).

**Thread pools.** <b>A</b> **thread pool** <b>i</b>s <b>a</b> <b>fix</b>ed <b>s</b>et <b>o</b>f <b>wor</b>ker <b>thre</b>ads <b>th</b>at <b>ta</b>ke <b>jo</b>bs <b>fr</b>om <b>a</b> <b>que</b>ue, <b>whi</b>ch <b>prev</b>ents <b>unlim</b>ited <b>thre</b>ads <b>fr</b>om <b>exhau</b>sting <b>mem</b>ory. <b>Si</b>ze <b>poo</b>ls <b>t</b>o <b>downs</b>tream <b>lim</b>its (<b>data</b>base <b>connec</b>tions, API <b>ra</b>te <b>lim</b>its); <b>u</b>se <b>boun</b>ded <b>que</b>ues <b>a</b>nd **back-pressure** (<b>sl</b>ow <b>produ</b>cers <b>wh</b>en <b>fu</b>ll); <b>pre</b>fer <b>asy</b>nc <b>I</b>/<b>O</b> (<b>No</b>de.<b>j</b>s <b>eve</b>nt <b>lo</b>op, <b>Pyt</b>hon <b>asyn</b>cio) <b>f</b>or <b>I</b>/<b>O</b>-<b>bou</b>nd <b>wo</b>rk; <b>avo</b>id <b>bloc</b>king <b>cal</b>ls.

**Connection pooling.** <b>Open</b>ing <b>a</b> <b>data</b>base <b>o</b>r HTTP <b>conne</b>ction <b>i</b>s <b>sl</b>ow (TCP + TLS <b>hands</b>hake + <b>log</b>in). <b>A</b> **connection pool** <b>kee</b>ps <b>connec</b>tions <b>op</b>en <b>a</b>nd <b>reu</b>ses <b>th</b>em. <b>Reu</b>se SDK HTTP <b>clie</b>nts (<b>ke</b>ep-<b>ali</b>ve; <b>cre</b>ate <b>th</b>em <b>on</b>ce <b>outs</b>ide <b>t</b>he <b>Lam</b>bda <b>hand</b>ler); <b>u</b>se DB <b>poo</b>ls <b>i</b>n <b>lo</b>ng-<b>runn</b>ing <b>ap</b>ps (HikariCP <b>e</b>tc.); <b>u</b>se **Relational Database Service (RDS) Proxy** <b>f</b>or <b>Lam</b>bda/<b>serve</b>rless (<b>pool</b>ing + <b>multip</b>lexing, IAM <b>au</b>th, <b>fas</b>ter <b>fail</b>over) <b>beca</b>use <b>thous</b>ands <b>o</b>f <b>sho</b>rt-<b>liv</b>ed <b>funct</b>ions <b>wou</b>ld <b>other</b>wise <b>exha</b>ust <b>t</b>he <b>data</b>base's <b>conne</b>ction <b>lim</b>it; <b>reu</b>se ElastiCache <b>connec</b>tions.

**Exam traps**
- "<b>Comp</b>ute <b>requ</b>ired <b>concur</b>rency" → <b>r</b>ps × <b>dura</b>tion.
- "<b>Ma</b>ny <b>Lamb</b>das <b>exha</b>ust DB <b>connec</b>tions" → **RDS Proxy**.
- "<b>Initi</b>alize DB <b>conne</b>ction <b>on</b>ce <b>p</b>er <b>enviro</b>nment" → **init outside the handler**.
- "<b>Prev</b>ent <b>co</b>ld <b>sta</b>rts <b>a</b>t <b>t</b>he 9 AM <b>pe</b>ak" → **scheduled provisioned concurrency**.

### Optimizing memory and compute (skill 4.3.2) `[also: DOP]`

**Lambda.** <b>Y</b>ou <b>cho</b>ose <b>on</b>ly **memory** (128 MB–10 GB); **CPU and network scale in proportion** (<b>abo</b>ut 1 <b>virt</b>ual CPU [vCPU] <b>a</b>t 1,769 MB, <b>u</b>p <b>t</b>o 6 vCPU). <b>Co</b>st = <b>mem</b>ory × <b>dura</b>tion, <b>s</b>o <b>a</b> CPU-<b>bou</b>nd <b>func</b>tion <b>giv</b>en <b>mo</b>re <b>mem</b>ory <b>fini</b>shes <b>fas</b>ter <b>a</b>nd <b>i</b>s <b>oft</b>en **cheaper overall**. <b>Fi</b>nd <b>t</b>he <b>swe</b>et <b>sp</b>ot <b>wi</b>th **AWS Lambda Power Tuning** (<b>a</b>n <b>op</b>en-<b>sou</b>rce <b>St</b>ep <b>Funct</b>ions <b>to</b>ol <b>th</b>at <b>ru</b>ns <b>yo</b>ur <b>func</b>tion <b>a</b>t <b>seve</b>ral <b>mem</b>ory <b>siz</b>es <b>a</b>nd <b>cha</b>rts <b>co</b>st <b>v</b>s <b>spe</b>ed) <b>o</b>r **Compute Optimizer** <b>Lam</b>bda <b>recommen</b>dations. <b>Wat</b>ch `Max Memory Used`. <b>U</b>se **arm64 (Graviton)** <b>f</b>or <b>abo</b>ut 20% <b>low</b>er <b>co</b>st <b>a</b>nd <b>oft</b>en <b>bet</b>ter <b>perfor</b>mance. <b>Red</b>uce <b>pack</b>age <b>si</b>ze <b>a</b>nd <b>in</b>it <b>wo</b>rk, <b>la</b>zy-<b>lo</b>ad <b>rar</b>ely <b>us</b>ed <b>modu</b>les, <b>reu</b>se <b>connec</b>tions <b>a</b>nd <b>avo</b>id <b>unnece</b>ssary SDK <b>cal</b>ls.

**EC2/containers.** <b>Rig</b>ht-<b>si</b>ze <b>inst</b>ance <b>fami</b>lies (<b>comp</b>ute- <b>o</b>r <b>mem</b>ory-<b>optim</b>ized), <b>u</b>se <b>Grav</b>iton, <b>u</b>se **Compute Optimizer** <b>recommen</b>dations, <b>cho</b>ose <b>approp</b>riate <b>Farg</b>ate <b>ta</b>sk CPU/<b>mem</b>ory <b>siz</b>es, <b>a</b>nd <b>u</b>se ECS <b>ta</b>sk <b>place</b>ment/<b>b</b>in <b>pack</b>ing.

**Code-level.** <b>Effic</b>ient <b>algor</b>ithms; <b>bat</b>ch API <b>cal</b>ls (`BatchGetItem`, `SendMessageBatch`, `PutRecords`); <b>parall</b>elize <b>I</b>/<b>O</b>; <b>comp</b>ress <b>payl</b>oads; <b>avo</b>id <b>t</b>he **N+1 query** <b>patt</b>ern (<b>o</b>ne <b>que</b>ry <b>f</b>or <b>a</b> <b>li</b>st, <b>th</b>en <b>o</b>ne <b>mo</b>re <b>p</b>er <b>it</b>em); <b>sel</b>ect <b>on</b>ly <b>nee</b>ded <b>attri</b>butes (`ProjectionExpression`); <b>u</b>se `Query` <b>n</b>ot `Scan`.

**Exam traps**
- "CPU-<b>hea</b>vy <b>Lam</b>bda <b>i</b>s <b>sl</b>ow" → **increase memory**.
- "<b>Fi</b>nd <b>t</b>he <b>co</b>st-<b>opti</b>mal <b>Lam</b>bda <b>mem</b>ory" → **Lambda Power Tuning / Compute Optimizer**.
- "<b>Red</b>uce <b>Lam</b>bda <b>co</b>st <b>wi</b>th <b>n</b>o <b>co</b>de <b>cha</b>nge" → **arm64** (<b>i</b>f <b>depend</b>encies <b>supp</b>ort <b>i</b>t).

### Optimizing messaging (skill 4.3.3) `[also: SAA]`

**What it is.** <b>Que</b>ues <b>a</b>nd <b>top</b>ics (<b>s</b>ee <b>Dom</b>ain 1) <b>c</b>an <b>b</b>e <b>tun</b>ed <b>f</b>or <b>co</b>st, <b>throu</b>ghput <b>a</b>nd <b>prote</b>ction <b>o</b>f <b>downs</b>tream <b>syst</b>ems.

- **SQS**: **long polling** (`WaitTimeSeconds=20`) <b>cu</b>ts <b>emp</b>ty <b>rece</b>ives <b>a</b>nd <b>co</b>st; **batching** (`SendMessageBatch`/`DeleteMessageBatch` <b>u</b>p <b>t</b>o 10; <b>Lam</b>bda ESM <b>bat</b>ch <b>si</b>ze + <b>batc</b>hing <b>win</b>dow); <b>a</b> <b>rig</b>ht-<b>siz</b>ed **visibility timeout**; <b>a</b> **DLQ** <b>t</b>o <b>st</b>op <b>poi</b>son <b>mess</b>ages <b>loop</b>ing; **First-In, First-Out (FIFO)** <b>on</b>ly <b>wh</b>en <b>orde</b>ring <b>i</b>s <b>requ</b>ired (<b>hi</b>gh-<b>throu</b>ghput <b>mo</b>de <b>f</b>or <b>sca</b>le; <b>mo</b>re <b>mess</b>age <b>gro</b>ups = <b>mo</b>re <b>parall</b>elism); **delay queues** <b>f</b>or <b>sched</b>uling; <b>u</b>se S3 <b>f</b>or <b>lar</b>ge <b>payl</b>oads; **SQS as a buffer** <b>t</b>o <b>smo</b>oth <b>spi</b>kes <b>f</b>or <b>slo</b>wer <b>consu</b>mers; **ESM maximum concurrency** <b>t</b>o <b>prot</b>ect <b>downs</b>tream <b>syst</b>ems; **partial batch responses**.
- **SNS fan-out**: <b>o</b>ne <b>publ</b>ish → <b>ma</b>ny SQS <b>que</b>ues/<b>Lamb</b>das <b>proce</b>ssing <b>i</b>n <b>para</b>llel <b>a</b>nd <b>indepen</b>dently (<b>n</b>o <b>repe</b>ated <b>publi</b>shing). **Filter policies** <b>me</b>an <b>subscr</b>ibers <b>rece</b>ive <b>on</b>ly <b>rele</b>vant <b>mess</b>ages (<b>le</b>ss <b>was</b>ted <b>proce</b>ssing). **Raw message delivery** <b>avo</b>ids <b>enve</b>lope <b>pars</b>ing. **FIFO topics** + FIFO <b>que</b>ues <b>wh</b>en <b>ord</b>er <b>matt</b>ers. `PublishBatch`.
- **EventBridge vs SNS**: EventBridge <b>f</b>or <b>ri</b>ch <b>cont</b>ent-<b>bas</b>ed <b>rout</b>ing <b>a</b>nd <b>ma</b>ny <b>sour</b>ces; SNS <b>f</b>or <b>hi</b>gh-<b>throu</b>ghput <b>f</b>an-<b>o</b>ut <b>wi</b>th <b>low</b>er <b>late</b>ncy.
- **Kinesis**: <b>bat</b>ch `PutRecords`, <b>Kine</b>sis <b>Prod</b>ucer <b>Libr</b>ary (KPL) <b>aggreg</b>ation, <b>enha</b>nced <b>f</b>an-<b>o</b>ut <b>f</b>or <b>ma</b>ny <b>consu</b>mers, <b>parallel</b>ization <b>fac</b>tor <b>f</b>or <b>Lam</b>bda.

**Exam traps**
- "<b>T</b>oo <b>ma</b>ny <b>emp</b>ty ReceiveMessage <b>cal</b>ls" → **long polling**.
- "<b>Red</b>uce API <b>cal</b>ls <b>wh</b>en <b>send</b>ing <b>ma</b>ny <b>mess</b>ages" → **batching**.
- "<b>Thr</b>ee <b>serv</b>ices <b>ea</b>ch <b>ne</b>ed <b>eve</b>ry <b>ord</b>er <b>eve</b>nt" → **SNS fan-out to three SQS queues**.
- "<b>Ea</b>ch <b>cons</b>umer <b>on</b>ly <b>nee</b>ds <b>so</b>me <b>mess</b>ages" → **filter policies**.

### Implementing caching (skill 4.3.4) `[also: SAA]`

**What it is.** <b>A</b> **cache** <b>kee</b>ps <b>a</b> <b>co</b>py <b>o</b>f <b>da</b>ta <b>i</b>n <b>a</b> <b>fas</b>ter <b>pla</b>ce <b>s</b>o <b>repe</b>ated <b>requ</b>ests <b>sk</b>ip <b>sl</b>ow <b>wo</b>rk. <b>A</b> **hit** <b>i</b>s <b>answ</b>ered <b>fr</b>om <b>t</b>he <b>cac</b>he; <b>a</b> **miss** <b>go</b>es <b>t</b>o <b>t</b>he <b>orig</b>inal <b>sou</b>rce <b>a</b>nd (<b>usua</b>lly) <b>fil</b>ls <b>t</b>he <b>cac</b>he. <b>T</b>he <b>co</b>st <b>i</b>s <b>th</b>at <b>cac</b>hed <b>da</b>ta <b>c</b>an <b>b</b>e **stale** (<b>o</b>ut <b>o</b>f <b>da</b>te), <b>s</b>o <b>eve</b>ry <b>cac</b>he <b>nee</b>ds <b>a</b> <b>pol</b>icy <b>f</b>or <b>fresh</b>ness.

**Amazon ElastiCache** <b>i</b>s <b>a</b> <b>mana</b>ged <b>i</b>n-<b>mem</b>ory <b>da</b>ta <b>sto</b>re (<b>Val</b>key, <b>Red</b>is OSS, <b>Memca</b>ched; <b>serve</b>rless <b>o</b>r <b>no</b>de-<b>bas</b>ed). <b>Yo</b>ur <b>a</b>pp <b>co</b>de <b>tal</b>ks <b>t</b>o <b>i</b>t.
- **Lazy loading (cache-aside)**: `get` <b>fr</b>om <b>cac</b>he → <b>o</b>n <b>a</b> <b>mi</b>ss <b>re</b>ad <b>t</b>he <b>data</b>base → `set` <b>in</b>to <b>t</b>he <b>cac</b>he <b>wi</b>th <b>a</b> **Time To Live (TTL)**. <b>Pr</b>os: <b>on</b>ly <b>reque</b>sted <b>da</b>ta <b>i</b>s <b>cac</b>hed, <b>a</b>nd <b>a</b> <b>cac</b>he <b>fail</b>ure <b>i</b>s <b>n</b>ot <b>fat</b>al. <b>Co</b>ns: **miss penalty** (<b>thr</b>ee <b>tri</b>ps: <b>cac</b>he, <b>data</b>base, <b>wri</b>te <b>ba</b>ck) <b>a</b>nd **stale** <b>da</b>ta <b>unt</b>il TTL.
- **Write-through**: <b>wri</b>te <b>t</b>o <b>t</b>he <b>data</b>base <b>a</b>nd <b>t</b>he <b>cac</b>he <b>toge</b>ther. <b>Pr</b>os: <b>da</b>ta <b>i</b>s <b>fre</b>sh. <b>Co</b>ns: **write penalty**, <b>a</b>nd <b>unr</b>ead <b>da</b>ta <b>fil</b>ls <b>t</b>he <b>cac</b>he (<b>u</b>se <b>a</b> TTL).
- **TTL on all keys** <b>a</b>nd **eviction policies** <b>wh</b>en <b>mem</b>ory <b>i</b>s <b>fu</b>ll.
- **Redis data structures**: <b>has</b>hes (<b>obje</b>cts), **sorted sets** (<b>leader</b>boards), `INCR` (<b>coun</b>ters/<b>ra</b>te <b>lim</b>its), <b>p</b>ub/<b>s</b>ub, <b>stre</b>ams; **cluster mode** <b>f</b>or <b>sca</b>le, <b>repl</b>icas <b>f</b>or <b>rea</b>ds <b>a</b>nd <b>Hi</b>gh <b>Availa</b>bility (HA); <b>al</b>so <b>a</b> **session store** <b>f</b>or <b>state</b>less <b>ap</b>ps.

**DynamoDB Accelerator (DAX)**: <b>a</b>n <b>i</b>n-<b>mem</b>ory <b>cac</b>he <b>bui</b>lt <b>f</b>or DynamoDB <b>giv</b>ing **microsecond** <b>rea</b>ds. <b>I</b>t <b>i</b>s **API-compatible** (<b>sw</b>ap <b>t</b>he <b>cli</b>ent; <b>alm</b>ost <b>n</b>o <b>co</b>de <b>cha</b>nge) <b>a</b>nd <b>h</b>as <b>a</b>n **item cache** (GetItem/BatchGetItem) <b>a</b>nd <b>a</b> **query cache** (<b>Que</b>ry/<b>Sc</b>an <b>resu</b>lts); <b>i</b>t <b>i</b>s <b>wri</b>te-<b>thro</b>ugh; <b>i</b>t <b>ser</b>ves **eventually consistent reads only** (<b>stro</b>ngly <b>consi</b>stent <b>rea</b>ds <b>pa</b>ss <b>thro</b>ugh <b>t</b>o DynamoDB); <b>i</b>t <b>ru</b>ns <b>i</b>n <b>yo</b>ur VPC <b>wi</b>th <b>a</b> <b>config</b>urable TTL. <b>N</b>ot <b>ide</b>al <b>f</b>or <b>wri</b>te-<b>hea</b>vy <b>workl</b>oads <b>o</b>r <b>rar</b>ely <b>repe</b>ated <b>rea</b>ds.

**Amazon CloudFront**: <b>a</b> <b>Cont</b>ent <b>Deli</b>very <b>Netw</b>ork (CDN) <b>cach</b>ing <b>sta</b>tic <b>a</b>nd <b>dyna</b>mic <b>cont</b>ent <b>a</b>t **edge locations** <b>ne</b>ar <b>use</b>rs. **Cache policies** (TTL <b>m</b>in/<b>defa</b>ult/<b>m</b>ax; <b>t</b>he **cache key** <b>i</b>s <b>t</b>he <b>head</b>ers/<b>cook</b>ies/<b>que</b>ry <b>stri</b>ngs <b>th</b>at <b>distin</b>guish <b>entr</b>ies: <b>ke</b>ep <b>i</b>t <b>mini</b>mal <b>f</b>or <b>a</b> <b>hi</b>gh <b>h</b>it <b>rat</b>io), **origin request policies**, **invalidations** (<b>o</b>r <b>u</b>se <b>versi</b>oned <b>fi</b>le <b>nam</b>es), **Origin Shield** (<b>a</b>n <b>ext</b>ra <b>cach</b>ing <b>lay</b>er <b>prote</b>cting <b>t</b>he <b>ori</b>gin), <b>compre</b>ssion, <b>cach</b>ing API GET <b>respo</b>nses, <b>a</b>nd <b>sig</b>ned URLs/<b>cook</b>ies <b>f</b>or <b>priv</b>ate <b>cont</b>ent.

**API Gateway caching** (REST): <b>p</b>er <b>sta</b>ge, TTL 0–3,600 <b>s</b> (<b>defa</b>ult 300), <b>cac</b>he <b>ke</b>ys <b>bui</b>lt <b>fr</b>om <b>param</b>eters, <b>p</b>er-<b>met</b>hod <b>overr</b>ides, <b>encry</b>ption. <b>Clie</b>nts <b>c</b>an <b>byp</b>ass <b>i</b>t <b>wi</b>th `Cache-Control: max-age=0` <b>on</b>ly <b>i</b>f <b>allo</b>wed (<b>requ</b>ire <b>authori</b>zation <b>f</b>or <b>invali</b>dation).

**In-function caching (Lambda)**: <b>glo</b>bal <b>varia</b>bles <b>a</b>nd `/tmp` <b>surv</b>ive <b>acr</b>oss <b>wa</b>rm <b>invoca</b>tions (<b>con</b>fig, <b>refer</b>ence <b>da</b>ta, <b>tok</b>ens); <b>t</b>he <b>Param</b>eters <b>a</b>nd <b>Secr</b>ets <b>exten</b>sion <b>h</b>as <b>i</b>ts <b>o</b>wn <b>cac</b>he.

**Choosing.**

| <b>Ne</b>ed | <b>Pi</b>ck |
|---|---|
| DynamoDB <b>re</b>ad-<b>hea</b>vy, <b>micros</b>econd, <b>mini</b>mal <b>co</b>de <b>cha</b>nge | **DAX** |
| <b>Red</b>uce SQL <b>data</b>base <b>lo</b>ad <b>f</b>or <b>repe</b>ated <b>quer</b>ies | **ElastiCache** (<b>la</b>zy <b>load</b>ing) |
| <b>Da</b>ta <b>mu</b>st <b>nev</b>er <b>b</b>e <b>sta</b>le <b>aft</b>er <b>wri</b>tes | **Write-through** |
| <b>Sa</b>me <b>sta</b>tic/API <b>respo</b>nses <b>f</b>or <b>glo</b>bal <b>use</b>rs | **CloudFront / API Gateway caching** |

**Exam traps**
- "DynamoDB <b>re</b>ad-<b>hea</b>vy, <b>micros</b>econd <b>late</b>ncy, <b>mini</b>mal <b>co</b>de <b>cha</b>nge" → **DAX**.
- "<b>Red</b>uce RDS <b>lo</b>ad <b>f</b>or <b>repe</b>ated <b>quer</b>ies" → **ElastiCache lazy loading**.
- "<b>Da</b>ta <b>mu</b>st <b>nev</b>er <b>b</b>e <b>sta</b>le <b>aft</b>er <b>wri</b>tes" → **write-through**.
- "<b>Glo</b>bal <b>use</b>rs <b>fet</b>ch <b>t</b>he <b>sa</b>me API <b>respo</b>nses" → **CloudFront / API Gateway caching**.

### Detecting performance bottlenecks with CloudWatch (skill 4.3.5) `[also: DOP]`

**What it is.** <b>A</b> **bottleneck** <b>i</b>s <b>t</b>he <b>slow</b>est <b>o</b>r <b>mo</b>st <b>constr</b>ained <b>pa</b>rt <b>o</b>f <b>a</b> <b>requ</b>est <b>pa</b>th; <b>spee</b>ding <b>u</b>p <b>anyt</b>hing <b>el</b>se <b>wi</b>ll <b>n</b>ot <b>he</b>lp. CloudWatch <b>pl</b>us <b>i</b>ts <b>compa</b>nion <b>too</b>ls <b>he</b>lp <b>y</b>ou <b>fi</b>nd <b>i</b>t.

- **Metrics to watch**: <b>Lam</b>bda `Duration` p99, `Throttles`, `ConcurrentExecutions`, `Init Duration` (<b>v</b>ia <b>Lo</b>gs <b>Insi</b>ghts), `IteratorAge`; API <b>Gate</b>way `Latency` <b>v</b>s `IntegrationLatency`; DynamoDB <b>throt</b>tles <b>a</b>nd `SuccessfulRequestLatency`; SQS `ApproximateAgeOfOldestMessage`; RDS CPU, <b>connec</b>tions <b>a</b>nd `ReadLatency`; ALB `TargetResponseTime`.
- **Tools**:
  - **Lambda Insights**: CPU, <b>mem</b>ory, <b>netw</b>ork <b>a</b>nd <b>co</b>ld <b>sta</b>rts <b>p</b>er <b>func</b>tion (<b>v</b>ia <b>a</b>n <b>exten</b>sion).
  - **Container Insights**: ECS/EKS CPU/<b>mem</b>ory <b>p</b>er <b>ta</b>sk/<b>p</b>od.
  - **Application Signals**: <b>serv</b>ice <b>late</b>ncy/<b>err</b>or SLOs.
  - **X-Ray / ServiceLens**: <b>tra</b>ces.
  - **Contributor Insights**: <b>t</b>op <b>talk</b>ers <b>a</b>nd <b>h</b>ot <b>ke</b>ys.
  - **Database Insights / Performance Insights**: <b>sl</b>ow SQL.
  - **CloudWatch RUM**: <b>fro</b>nt-<b>e</b>nd <b>perfor</b>mance <b>f</b>or <b>re</b>al <b>use</b>rs.
  - **Synthetics**, **anomaly detection**, **Metrics Insights** (SQL <b>ov</b>er <b>metr</b>ics <b>t</b>o <b>fi</b>nd <b>t</b>he <b>t</b>op-<b>N</b> <b>slow</b>est <b>funct</b>ions), <b>a</b>nd **CodeGuru Profiler** (<b>runt</b>ime <b>profi</b>ling <b>o</b>f <b>h</b>ot <b>co</b>de <b>pat</b>hs, <b>whe</b>re <b>avail</b>able).
- **Method**: <b>sta</b>rt <b>fr</b>om <b>t</b>he <b>us</b>er-<b>fac</b>ing <b>late</b>ncy/<b>err</b>or <b>met</b>ric → <b>fi</b>nd <b>t</b>he <b>slow</b>est <b>serv</b>ice <b>i</b>n <b>tra</b>ces → <b>dri</b>ll <b>in</b>to <b>i</b>ts <b>metr</b>ics/<b>lo</b>gs → <b>f</b>ix (<b>capa</b>city, <b>cach</b>ing, <b>que</b>ry/<b>ind</b>ex, <b>concur</b>rency, <b>co</b>de) → <b>ver</b>ify <b>wi</b>th <b>metr</b>ics.

**Exam traps**
- "<b>Iden</b>tify <b>whi</b>ch DynamoDB <b>ke</b>ys <b>a</b>re <b>h</b>ot" → **Contributor Insights**.
- "<b>P</b>er-<b>func</b>tion <b>mem</b>ory/CPU <b>det</b>ail" → **Lambda Insights**.
- "<b>Que</b>ue <b>back</b>log <b>grow</b>ing" → `ApproximateAgeOfOldestMessage` → <b>sca</b>le <b>consu</b>mers.

### AI tools for optimization (skill 4.3.6)

**What it is.** AI <b>too</b>ls <b>c</b>an <b>insp</b>ect <b>co</b>de <b>a</b>nd <b>infrast</b>ructure <b>a</b>nd <b>sugg</b>est <b>whe</b>re <b>t</b>o <b>sa</b>ve <b>ti</b>me <b>a</b>nd <b>mon</b>ey.

- **Kiro**: <b>anal</b>yzes <b>co</b>de <b>f</b>or <b>ineffic</b>iencies (<b>N</b>+1 <b>cal</b>ls, <b>unbou</b>nded <b>sca</b>ns, <b>lo</b>ng <b>synchr</b>onous <b>cha</b>ins), <b>prop</b>oses <b>refac</b>tors (<b>batc</b>hing, <b>cach</b>ing, <b>asy</b>nc <b>I</b>/<b>O</b>), <b>rig</b>ht-<b>siz</b>es <b>Infrast</b>ructure <b>a</b>s <b>Co</b>de (IaC; <b>Lam</b>bda <b>mem</b>ory, arm64), <b>wri</b>tes <b>bench</b>marks/<b>tes</b>ts <b>t</b>o <b>vali</b>date <b>improv</b>ements; <b>stee</b>ring <b>fil</b>es <b>capt</b>ure <b>perfor</b>mance <b>stand</b>ards.
- **AWS DevOps Agent**: <b>recommen</b>dations <b>o</b>n **infrastructure optimization**, <b>observa</b>bility, <b>t</b>he <b>deplo</b>yment <b>pipe</b>line <b>a</b>nd <b>resil</b>ience, <b>bas</b>ed <b>o</b>n <b>yo</b>ur <b>enviro</b>nment <b>a</b>nd <b>incid</b>ents.
- **AWS Compute Optimizer**: <b>mach</b>ine-<b>lear</b>ning <b>rights</b>izing <b>f</b>or <b>Lam</b>bda <b>mem</b>ory, EC2, <b>Elas</b>tic <b>Blo</b>ck <b>Sto</b>re (EBS) <b>a</b>nd ECS <b>o</b>n <b>Farg</b>ate. **CloudWatch** <b>anom</b>aly <b>detec</b>tion <b>a</b>nd AI-<b>assi</b>sted <b>investi</b>gations <b>f</b>or <b>perfor</b>mance <b>regres</b>sions. **Amazon Bedrock** <b>t</b>o <b>summa</b>rize <b>profi</b>ling <b>da</b>ta/<b>lo</b>gs <b>i</b>n <b>cus</b>tom <b>tool</b>ing.

**Exam traps**
- "AI <b>sugges</b>tions <b>t</b>o <b>ma</b>ke <b>a</b> <b>sl</b>ow <b>func</b>tion <b>fas</b>ter <b>a</b>nd <b>chea</b>per" → **Kiro analysis + Compute Optimizer**.
- "<b>Det</b>ect <b>perfor</b>mance <b>anoma</b>lies <b>automat</b>ically" → **CloudWatch anomaly detection / investigations**.

---

## Gotchas and exam traps

- API <b>Gate</b>way **502** = <b>b</b>ad <b>Lam</b>bda <b>resp</b>onse <b>for</b>mat/<b>err</b>or; **504** = > 29 <b>s</b>; **403 Missing Authentication Token** = <b>wro</b>ng <b>pa</b>th/<b>sta</b>ge.
- `Init Duration` <b>on</b>ly <b>o</b>n <b>co</b>ld <b>sta</b>rts; `Max Memory Used` ≈ <b>confi</b>gured → <b>rai</b>se <b>mem</b>ory.
- `Latency` − `IntegrationLatency` = API <b>Gate</b>way <b>over</b>head.
- <b>X</b>-<b>R</b>ay **annotations** <b>a</b>re <b>inde</b>xed/<b>filte</b>rable; **metadata** <b>i</b>sn't.
- <b>Lam</b>bda <b>trac</b>ing <b>nee</b>ds **active tracing + X-Ray permissions**; EC2/ECS <b>ne</b>ed <b>t</b>he **daemon/ADOT**.
- **EMF** = <b>metr</b>ics <b>fr</b>om <b>lo</b>gs, <b>n</b>o API <b>late</b>ncy; `PutMetricData` <b>ad</b>ds <b>cal</b>ls.
- <b>Met</b>ric <b>filt</b>ers <b>ar</b>en't <b>retroa</b>ctive.
- <b>Concur</b>rency = <b>r</b>ps × <b>dura</b>tion; **RDS Proxy** <b>f</b>or <b>conne</b>ction <b>exhau</b>stion.
- <b>Mo</b>re <b>Lam</b>bda <b>mem</b>ory = <b>mo</b>re CPU (<b>c</b>an <b>low</b>er <b>co</b>st).
- **Long polling** + <b>batc</b>hing <b>c</b>ut SQS <b>co</b>st; **filter policies** <b>c</b>ut <b>was</b>ted <b>f</b>an-<b>o</b>ut <b>wo</b>rk.
- DAX = DynamoDB <b>on</b>ly, <b>event</b>ually <b>consi</b>stent <b>rea</b>ds <b>on</b>ly.
- <b>La</b>zy <b>load</b>ing → <b>sta</b>le/<b>mi</b>ss <b>pena</b>lty; <b>wri</b>te-<b>thro</b>ugh → <b>fre</b>sh <b>b</b>ut <b>wri</b>te <b>co</b>st.
- <b>Sta</b>ck <b>eve</b>nts <b>sh</b>ow <b>t</b>he **first** <b>fail</b>ure; ECS <b>stop</b>ped <b>rea</b>son <b>expl</b>ains <b>ta</b>sk <b>fail</b>ures.

## Quick-recall summary

- **Root cause**: <b>integr</b>ation <b>err</b>or <b>tab</b>le (API <b>Gate</b>way 4xx/5xx, <b>Lam</b>bda <b>time</b>outs/OOM/<b>throt</b>tles/<b>permis</b>sions, SQS/<b>str</b>eam <b>retr</b>ies, DynamoDB <b>err</b>ors, S3 <b>au</b>th, CORS, <b>Bedr</b>ock <b>err</b>ors), <b>Lam</b>bda REPORT <b>lin</b>es, <b>metr</b>ics <b>p</b>er <b>serv</b>ice, <b>X</b>-<b>R</b>ay <b>segm</b>ents/<b>annota</b>tions/<b>serv</b>ice <b>m</b>ap, <b>Lo</b>gs <b>Insi</b>ghts <b>quer</b>ies <b>a</b>nd <b>fil</b>ter <b>patt</b>erns, <b>deplo</b>yment <b>lo</b>gs <b>p</b>er <b>to</b>ol, AI-<b>assi</b>sted <b>anal</b>ysis (<b>Ki</b>ro, DevOps <b>Age</b>nt, CloudWatch <b>investi</b>gations).
- **Observability**: <b>struc</b>tured JSON <b>lo</b>gs <b>wi</b>th <b>correl</b>ation IDs <b>a</b>nd <b>l</b>og <b>lev</b>els (<b>Power</b>tools), <b>cus</b>tom <b>metr</b>ics (EMF, PutMetricData, <b>met</b>ric <b>filt</b>ers, <b>hi</b>gh <b>resol</b>ution), <b>ala</b>rms + <b>quo</b>ta/<b>deplo</b>yment <b>notific</b>ations, <b>X</b>-<b>R</b>ay/ADOT <b>trac</b>ing, <b>hea</b>lth <b>che</b>cks/<b>pro</b>bes/<b>cana</b>ries.
- **Optimization**: <b>concur</b>rency (<b>provis</b>ioned/<b>rese</b>rved, <b>au</b>to <b>scal</b>ing, <b>poo</b>ls, RDS <b>Pro</b>xy), <b>mem</b>ory/<b>comp</b>ute (<b>pow</b>er <b>tun</b>ing, arm64, <b>effic</b>ient <b>cal</b>ls), <b>messa</b>ging (<b>lo</b>ng <b>poll</b>ing, <b>batc</b>hing, <b>f</b>an-<b>o</b>ut, <b>filt</b>ers), <b>cach</b>ing (ElastiCache <b>strat</b>egies, DAX, CloudFront, API <b>Gate</b>way, <b>i</b>n-<b>func</b>tion), <b>bottl</b>eneck <b>detec</b>tion (<b>Lam</b>bda/<b>Conta</b>iner <b>Insi</b>ghts, <b>Contri</b>butor <b>Insi</b>ghts, <b>Applic</b>ation <b>Sign</b>als), AI <b>optimi</b>zation <b>too</b>ls.
