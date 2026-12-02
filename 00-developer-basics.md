# Developer Basics (the 101 layer)

> <b>Pla</b>in-<b>Engl</b>ish <b>explan</b>ations <b>o</b>f <b>t</b>he <b>soft</b>ware, <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>face (API), <b>da</b>ta, <b>secu</b>rity <b>a</b>nd <b>Artif</b>icial <b>Intell</b>igence (AI) <b>ide</b>as <b>t</b>he DVA-C03 <b>not</b>es <b>re</b>ly <b>o</b>n. <b>Clo</b>ud <b>Practi</b>tioner <b>bas</b>ics <b>a</b>re <b>le</b>ft <b>o</b>ut. <b>T</b>he <b>dom</b>ain <b>fil</b>es (01 <b>t</b>o 04) <b>a</b>re **self-contained** <b>a</b>nd <b>expl</b>ain <b>eve</b>ry <b>conc</b>ept <b>inl</b>ine, <b>s</b>o <b>y</b>ou <b>d</b>o <b>n</b>ot <b>ne</b>ed <b>th</b>is <b>pa</b>ge <b>t</b>o <b>fol</b>low <b>th</b>em; <b>u</b>se <b>i</b>t <b>a</b>s <b>a</b>n <b>opti</b>onal <b>qui</b>ck <b>refer</b>ence. <b>Ea</b>ch <b>ent</b>ry <b>bel</b>ow <b>giv</b>es **what it is**, **an example**, <b>a</b>nd **where it shows up in AWS**. <b>Abbrevi</b>ations <b>a</b>re <b>i</b>n [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md).

## How DVA questions think

DVA <b>as</b>ks *<b>wh</b>at <b>co</b>de, <b>configu</b>ration <b>o</b>r <b>serv</b>ice <b>feat</b>ure <b>a</b> <b>devel</b>oper <b>us</b>es* <b>t</b>o <b>ma</b>ke <b>a</b>n <b>a</b>pp <b>wo</b>rk, <b>sec</b>ure, <b>deplo</b>yable <b>a</b>nd <b>fa</b>st: <b>whi</b>ch <b>Soft</b>ware <b>Develo</b>pment <b>K</b>it (SDK) <b>ca</b>ll, <b>whi</b>ch <b>Lam</b>bda <b>sett</b>ing, <b>whi</b>ch DynamoDB <b>k</b>ey <b>des</b>ign, <b>whi</b>ch <b>hea</b>der, <b>whi</b>ch <b>deplo</b>yment <b>configu</b>ration, <b>whi</b>ch <b>l</b>og <b>tel</b>ls <b>y</b>ou <b>w</b>hy <b>i</b>t <b>bro</b>ke. <b>Re</b>ad <b>ea</b>ch <b>scen</b>ario <b>f</b>or <b>i</b>ts **constraint word**; <b>i</b>t <b>usua</b>lly <b>poi</b>nts <b>t</b>o <b>o</b>ne <b>fam</b>ily <b>o</b>f <b>answ</b>ers:

| <b>Const</b>raint <b>wo</b>rd | <b>Usua</b>lly <b>mea</b>ns |
|---|---|
| "<b>lea</b>st <b>operat</b>ional <b>over</b>head" / "<b>mini</b>mal <b>co</b>de <b>chan</b>ges" | <b>Mana</b>ged <b>feat</b>ure/<b>configu</b>ration (<b>Lam</b>bda <b>destin</b>ations, <b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice [SQS] <b>De</b>ad-<b>Let</b>ter <b>Que</b>ue [DLQ], API <b>Gate</b>way <b>valid</b>ation) <b>ov</b>er <b>cus</b>tom <b>co</b>de |
| "<b>mo</b>st <b>sec</b>ure" | <b>Tempo</b>rary <b>creden</b>tials (<b>rol</b>es), <b>lea</b>st <b>privi</b>lege, <b>n</b>o <b>secr</b>ets <b>i</b>n <b>co</b>de, <b>encry</b>ption <b>wi</b>th <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice (KMS) |
| "<b>deco</b>uple" / "<b>asynch</b>ronous" | SQS, <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice (SNS), EventBridge, <b>St</b>ep <b>Funct</b>ions |
| "<b>re</b>al <b>ti</b>me" | <b>Kine</b>sis/<b>stre</b>ams, WebSockets, DynamoDB <b>Stre</b>ams |
| "<b>with</b>out <b>impac</b>ting <b>produ</b>ction" | <b>Alia</b>ses, <b>sta</b>ges, <b>can</b>ary, <b>sepa</b>rate <b>enviro</b>nments |

<b>W</b>hy <b>the</b>se <b>m</b>ap <b>th</b>is <b>w</b>ay: <b>mana</b>ged <b>feat</b>ures <b>a</b>re <b>alre</b>ady <b>bui</b>lt, <b>tes</b>ted <b>a</b>nd <b>patc</b>hed <b>b</b>y AWS (<b>le</b>ss <b>t</b>o <b>oper</b>ate); <b>tempo</b>rary <b>creden</b>tials <b>exp</b>ire <b>b</b>y <b>thems</b>elves (<b>a</b> <b>lea</b>ked <b>o</b>ne <b>i</b>s <b>sho</b>rt-<b>liv</b>ed); <b>que</b>ues <b>a</b>nd <b>eve</b>nts <b>p</b>ut <b>a</b> <b>buf</b>fer <b>betw</b>een <b>compo</b>nents (<b>s</b>o <b>th</b>ey <b>st</b>op <b>depen</b>ding <b>o</b>n <b>ea</b>ch <b>oth</b>er <b>bei</b>ng <b>u</b>p); <b>stre</b>ams <b>ke</b>ep <b>orde</b>red, <b>repla</b>yable <b>reco</b>rds (<b>s</b>o <b>th</b>ey <b>su</b>it <b>conti</b>nuous <b>da</b>ta); <b>alia</b>ses, <b>sta</b>ges <b>a</b>nd <b>cana</b>ries <b>l</b>et <b>y</b>ou <b>se</b>nd <b>on</b>ly <b>a</b> <b>sli</b>ce <b>o</b>f <b>traf</b>fic <b>t</b>o <b>a</b> <b>cha</b>nge (<b>s</b>o <b>a</b> <b>mist</b>ake <b>nev</b>er <b>hi</b>ts <b>ever</b>yone).

---

## Software and API concepts

### API
**What it is.** <b>A</b>n **Application Programming Interface** <b>i</b>s <b>a</b> <b>defi</b>ned <b>w</b>ay <b>f</b>or <b>o</b>ne <b>prog</b>ram <b>t</b>o <b>a</b>sk <b>anot</b>her <b>t</b>o <b>d</b>o <b>somet</b>hing, <b>li</b>ke <b>a</b> <b>resta</b>urant <b>me</b>nu: <b>y</b>ou <b>m</b>ay <b>on</b>ly <b>ord</b>er <b>wh</b>at <b>i</b>s <b>lis</b>ted, <b>i</b>n <b>t</b>he <b>lis</b>ted <b>for</b>mat, <b>a</b>nd <b>t</b>he <b>kitc</b>hen's <b>inter</b>nals <b>st</b>ay <b>hid</b>den.
**Example.** <b>A</b> <b>weat</b>her <b>serv</b>ice API <b>le</b>ts <b>yo</b>ur <b>a</b>pp <b>se</b>nd "<b>fore</b>cast <b>f</b>or <b>Tok</b>yo" <b>a</b>nd <b>rece</b>ive <b>struc</b>tured <b>da</b>ta <b>ba</b>ck.
**Where in AWS.** <b>Eve</b>ry AWS <b>act</b>ion (<b>cre</b>ate <b>a</b> <b>buc</b>ket, <b>p</b>ut <b>a</b> DynamoDB <b>it</b>em) <b>i</b>s <b>a</b>n API <b>ca</b>ll. <b>T</b>he <b>cons</b>ole, <b>Comm</b>and <b>Li</b>ne <b>Inter</b>face (CLI) <b>a</b>nd <b>Soft</b>ware <b>Develo</b>pment <b>Ki</b>ts (SDKs) <b>a</b>ll <b>ca</b>ll <b>t</b>he <b>sa</b>me APIs. <b>Y</b>ou <b>al</b>so <b>bui</b>ld <b>yo</b>ur <b>o</b>wn APIs <b>wi</b>th API <b>Gate</b>way.

### REST and HTTP methods
**What it is.** **Representational State Transfer (REST)** <b>i</b>s <b>a</b> <b>sty</b>le <b>o</b>f API <b>bui</b>lt <b>o</b>n <b>t</b>he <b>w</b>eb's <b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol (HTTP). <b>Thi</b>ngs ("<b>resou</b>rces") <b>ha</b>ve <b>addre</b>sses (`/orders/123`) <b>a</b>nd <b>y</b>ou <b>a</b>ct <b>o</b>n <b>th</b>em <b>wi</b>th **methods**: `GET` (<b>re</b>ad), `POST` (<b>cre</b>ate), `PUT` (<b>repl</b>ace), `PATCH` (<b>part</b>ial <b>upd</b>ate), `DELETE`. <b>Respo</b>nses <b>car</b>ry **status codes**: 200 OK, 201 <b>Crea</b>ted, 400 <b>b</b>ad <b>requ</b>est, 401 <b>unauthen</b>ticated, 403 <b>forbi</b>dden, 404 <b>n</b>ot <b>fou</b>nd, 409 <b>conf</b>lict, 429 <b>throt</b>tled, 500 <b>ser</b>ver <b>err</b>or, 502 <b>b</b>ad <b>gate</b>way, 503 <b>unavai</b>lable, 504 <b>time</b>out. <b>Roug</b>hly: 2xx <b>succ</b>ess, 4xx <b>t</b>he <b>cal</b>ler's <b>fau</b>lt, 5xx <b>t</b>he <b>ser</b>ver's <b>fau</b>lt.
**Example.** `GET /orders/123` <b>retu</b>rns <b>ord</b>er 123; `DELETE /orders/123` <b>remo</b>ves <b>i</b>t; <b>a</b> <b>miss</b>ing <b>ord</b>er <b>giv</b>es 404.
**Where in AWS.** API <b>Gate</b>way REST <b>a</b>nd HTTP APIs, <b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer (ALB) <b>targ</b>ets, <b>Lam</b>bda <b>func</b>tion URLs, <b>a</b>nd <b>t</b>he AWS <b>serv</b>ice APIs <b>thems</b>elves (HTTP <b>und</b>er <b>t</b>he <b>ho</b>od).

### GraphQL and WebSocket
**What it is.** **Graph Query Language (GraphQL)** <b>le</b>ts <b>a</b> <b>cli</b>ent <b>a</b>sk <b>f</b>or <b>exac</b>tly <b>t</b>he <b>fie</b>lds <b>i</b>t <b>nee</b>ds <b>i</b>n <b>o</b>ne <b>requ</b>est (<b>inst</b>ead <b>o</b>f <b>seve</b>ral <b>fix</b>ed REST <b>endpo</b>ints). **WebSocket** <b>kee</b>ps <b>a</b> <b>conne</b>ction <b>op</b>en <b>i</b>n <b>bo</b>th <b>direc</b>tions <b>s</b>o <b>t</b>he <b>ser</b>ver <b>c</b>an <b>pu</b>sh <b>mess</b>ages <b>with</b>out <b>bei</b>ng <b>ask</b>ed (<b>li</b>ke <b>a</b> <b>pho</b>ne <b>ca</b>ll <b>ver</b>sus <b>send</b>ing <b>lett</b>ers).
**Example.** GraphQL: "<b>gi</b>ve <b>m</b>e <b>t</b>he <b>us</b>er's <b>na</b>me <b>a</b>nd <b>la</b>st <b>thr</b>ee <b>ord</b>er <b>tot</b>als" <b>i</b>n <b>o</b>ne <b>que</b>ry. WebSocket: <b>a</b> <b>ch</b>at <b>a</b>pp <b>recei</b>ving <b>a</b> <b>n</b>ew <b>mess</b>age <b>insta</b>ntly.
**Where in AWS.** AWS AppSync <b>prov</b>ides <b>mana</b>ged GraphQL; API <b>Gate</b>way WebSocket APIs (`$connect`, `$disconnect`, `@connections` <b>t</b>o <b>pu</b>sh) <b>pow</b>er <b>ch</b>at <b>a</b>nd <b>li</b>ve <b>dashb</b>oards.

### SDK and CLI
**What it is.** <b>A</b>n **SDK** (<b>soft</b>ware <b>develo</b>pment <b>k</b>it) <b>i</b>s <b>a</b> <b>libr</b>ary <b>f</b>or <b>a</b> <b>progra</b>mming <b>lang</b>uage <b>th</b>at <b>wra</b>ps <b>a</b>n API <b>i</b>n <b>nor</b>mal <b>func</b>tion <b>cal</b>ls <b>a</b>nd <b>hand</b>les <b>sign</b>ing, <b>retr</b>ies, <b>pagin</b>ation <b>a</b>nd <b>err</b>ors. <b>T</b>he **AWS CLI** <b>i</b>s <b>t</b>he <b>sa</b>me API <b>acc</b>ess <b>fr</b>om <b>a</b> <b>term</b>inal.
**Example.** <b>Pyt</b>hon: `s3.get_object(Bucket="b", Key="k")`; <b>term</b>inal: `aws s3 ls`.
**Where in AWS.** boto3 (<b>Pyt</b>hon), AWS SDK <b>f</b>or JavaScript v3, <b>Ja</b>va v2 <b>a</b>nd <b>oth</b>ers; <b>t</b>he CLI; `sam` <b>a</b>nd `cdk` <b>too</b>ls <b>bui</b>ld <b>o</b>n <b>th</b>em. <b>Lam</b>bda <b>shi</b>ps <b>t</b>he SDK <b>i</b>n <b>i</b>ts <b>runt</b>imes.

### Request signing (SigV4)
**What it is.** <b>Eve</b>ry AWS API <b>requ</b>est <b>mu</b>st <b>pro</b>ve <b>w</b>ho <b>se</b>nt <b>i</b>t <b>a</b>nd <b>th</b>at <b>i</b>t <b>w</b>as <b>n</b>ot <b>chan</b>ged. **Signature Version 4** <b>comp</b>utes <b>a</b> <b>signa</b>ture <b>fr</b>om <b>t</b>he <b>requ</b>est <b>deta</b>ils <b>pl</b>us <b>t</b>he <b>cal</b>ler's **secret key** (<b>t</b>he <b>sec</b>ret <b>its</b>elf <b>i</b>s <b>nev</b>er <b>se</b>nt). AWS <b>recom</b>putes <b>i</b>t <b>a</b>nd <b>comp</b>ares.
**Example.** <b>A</b> <b>r</b>aw HTTP <b>ca</b>ll <b>t</b>o <b>a</b>n IAM-<b>prote</b>cted API <b>Gate</b>way <b>mu</b>st <b>b</b>e SigV4-<b>sig</b>ned, <b>o</b>r <b>i</b>t <b>ge</b>ts 403.
**Where in AWS.** <b>T</b>he SDKs <b>a</b>nd CLI <b>d</b>o <b>i</b>t <b>automat</b>ically; <b>y</b>ou <b>d</b>o <b>i</b>t <b>b</b>y <b>ha</b>nd <b>on</b>ly <b>f</b>or <b>r</b>aw HTTP <b>cal</b>ls (IAM-<b>autho</b>rized API <b>Gate</b>way, <b>Lam</b>bda <b>func</b>tion URLs <b>wi</b>th `AWS_IAM`). <b>Clo</b>ck <b>sk</b>ew <b>bre</b>aks <b>signa</b>tures (`SignatureDoesNotMatch`).

### Pagination
**What it is.** APIs <b>ret</b>urn <b>b</b>ig <b>res</b>ult <b>se</b>ts <b>i</b>n **pages** <b>inst</b>ead <b>o</b>f <b>a</b>ll <b>a</b>t <b>on</b>ce. <b>Ea</b>ch <b>pa</b>ge <b>m</b>ay <b>incl</b>ude <b>a</b> <b>tok</b>en (`NextToken`, `LastEvaluatedKey`); <b>y</b>ou <b>ke</b>ep <b>call</b>ing <b>wi</b>th <b>i</b>t <b>unt</b>il <b>no</b>ne <b>i</b>s <b>retu</b>rned.
**Example.** <b>List</b>ing <b>a</b>n S3 <b>buc</b>ket <b>retu</b>rns <b>a</b>t <b>mo</b>st 1,000 <b>obje</b>cts <b>p</b>er <b>ca</b>ll; <b>a</b> <b>mill</b>ion <b>obje</b>cts <b>ne</b>ed 1,000 <b>cal</b>ls.
**Where in AWS.** S3 `ListObjectsV2`, DynamoDB `Query`/`Scan` (1 MB <b>p</b>er <b>pa</b>ge), CloudWatch <b>Lo</b>gs, EC2 <b>desc</b>ribe <b>cal</b>ls. SDK **paginators** <b>lo</b>op <b>f</b>or <b>y</b>ou.

### Synchronous vs asynchronous
**What it is.** **Synchronous**: <b>t</b>he <b>cal</b>ler <b>wai</b>ts <b>f</b>or <b>t</b>he <b>res</b>ult (<b>a</b> <b>pho</b>ne <b>ca</b>ll). **Asynchronous**: <b>t</b>he <b>cal</b>ler <b>han</b>ds <b>t</b>he <b>wo</b>rk <b>ov</b>er <b>a</b>nd <b>carr</b>ies <b>o</b>n; <b>t</b>he <b>res</b>ult, <b>i</b>f <b>a</b>ny, <b>arri</b>ves <b>lat</b>er (<b>a</b> <b>te</b>xt <b>mess</b>age).
**Example.** <b>Synchr</b>onous: <b>a</b> <b>brow</b>ser <b>as</b>ks <b>f</b>or <b>a</b> <b>prod</b>uct <b>pa</b>ge <b>a</b>nd <b>wai</b>ts. <b>Asynch</b>ronous: <b>plac</b>ing <b>a</b>n <b>ord</b>er <b>pu</b>ts <b>a</b> <b>mess</b>age <b>o</b>n <b>a</b> <b>que</b>ue <b>a</b>nd <b>retu</b>rns "<b>rece</b>ived".
**Where in AWS.** <b>Sy</b>nc: API <b>Gate</b>way → <b>Lam</b>bda. <b>Asy</b>nc: <b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice (S3) <b>eve</b>nt → <b>Lam</b>bda, SQS, SNS, EventBridge, <b>Lam</b>bda `Event` <b>invoca</b>tions.

### Tightly vs loosely coupled
**What it is.** **Tightly coupled** <b>compo</b>nents <b>ca</b>ll <b>ea</b>ch <b>oth</b>er <b>dire</b>ctly <b>a</b>nd <b>fa</b>il <b>toge</b>ther. **Loosely coupled** <b>compo</b>nents <b>commun</b>icate <b>thro</b>ugh <b>a</b> <b>middl</b>eman (<b>que</b>ue, <b>top</b>ic, <b>eve</b>nt <b>b</b>us), <b>s</b>o <b>o</b>ne <b>c</b>an <b>b</b>e <b>sl</b>ow, <b>bu</b>sy <b>o</b>r <b>do</b>wn <b>with</b>out <b>brea</b>king <b>t</b>he <b>oth</b>er.
**Example.** <b>A</b> <b>w</b>eb <b>ser</b>ver <b>th</b>at <b>cal</b>ls <b>a</b> <b>bill</b>ing <b>ser</b>ver <b>dire</b>ctly <b>sta</b>lls <b>wh</b>en <b>bill</b>ing <b>i</b>s <b>sl</b>ow; <b>wi</b>th <b>a</b> <b>que</b>ue <b>betw</b>een <b>th</b>em <b>i</b>t <b>ju</b>st <b>kee</b>ps <b>tak</b>ing <b>ord</b>ers.
**Where in AWS.** SQS, SNS, EventBridge, <b>Kine</b>sis <b>a</b>nd <b>St</b>ep <b>Funct</b>ions <b>a</b>re <b>t</b>he <b>stan</b>dard <b>decou</b>pling <b>too</b>ls.

### Event-driven architecture
**What it is.** <b>Compo</b>nents <b>anno</b>unce **events** ("<b>ord</b>er <b>pla</b>ced") <b>a</b>nd <b>oth</b>ers <b>rea</b>ct, <b>rat</b>her <b>th</b>an <b>bei</b>ng <b>to</b>ld <b>wh</b>at <b>t</b>o <b>d</b>o. <b>T</b>he <b>sen</b>der <b>do</b>es <b>n</b>ot <b>kn</b>ow <b>w</b>ho <b>i</b>s <b>liste</b>ning.
**Example.** <b>A</b>n <b>ima</b>ge <b>upl</b>oad <b>eve</b>nt <b>trig</b>gers <b>a</b> <b>thumb</b>nail <b>gener</b>ator, <b>a</b> <b>vir</b>us <b>sc</b>an <b>a</b>nd <b>a</b>n <b>inde</b>xer <b>indepen</b>dently.
**Where in AWS.** S3 <b>Eve</b>nt <b>Notific</b>ations, EventBridge <b>rul</b>es, SNS <b>top</b>ics, DynamoDB <b>Stre</b>ams, <b>Lam</b>bda <b>trig</b>gers.

### Idempotency
**What it is.** <b>A</b>n <b>opera</b>tion <b>i</b>s **idempotent** <b>i</b>f <b>doi</b>ng <b>i</b>t <b>twi</b>ce <b>h</b>as <b>t</b>he <b>sa</b>me <b>eff</b>ect <b>a</b>s <b>on</b>ce. <b>I</b>t <b>matt</b>ers <b>beca</b>use <b>retr</b>ies <b>a</b>nd "<b>a</b>t-<b>lea</b>st-<b>on</b>ce" <b>deli</b>very <b>prod</b>uce <b>dupli</b>cates.
**Example.** "<b>S</b>et <b>sta</b>tus <b>t</b>o PAID" <b>i</b>s <b>idemp</b>otent; "<b>a</b>dd 100 <b>y</b>en <b>t</b>o <b>t</b>he <b>bala</b>nce" <b>i</b>s <b>n</b>ot, <b>unl</b>ess <b>guar</b>ded <b>b</b>y <b>a</b> <b>uni</b>que <b>requ</b>est ID <b>th</b>at <b>i</b>s <b>chec</b>ked <b>fir</b>st.
**Where in AWS.** <b>Idempo</b>tency <b>tok</b>ens (`ClientToken`, `ClientRequestToken`), DynamoDB <b>condit</b>ional <b>wri</b>tes, SQS FIFO <b>dedupli</b>cation, <b>t</b>he <b>Power</b>tools <b>f</b>or AWS <b>Lam</b>bda <b>idempo</b>tency <b>util</b>ity (<b>sto</b>res <b>ke</b>ys <b>i</b>n DynamoDB).

### Retries, exponential backoff and jitter
**What it is.** <b>Wh</b>en <b>a</b> <b>ca</b>ll <b>fai</b>ls <b>wi</b>th <b>a</b> <b>tempo</b>rary <b>err</b>or (<b>throt</b>tling 429/`ThrottlingException`, <b>trans</b>ient 5xx), <b>t</b>ry <b>aga</b>in <b>aft</b>er <b>wait</b>ing, <b>wi</b>th <b>t</b>he <b>wa</b>it <b>grow</b>ing (1, 2, 4, 8 <b>s</b>...: **exponential backoff**) <b>pl</b>us <b>a</b> <b>ran</b>dom <b>amo</b>unt (**jitter**) <b>s</b>o <b>ma</b>ny <b>clie</b>nts <b>d</b>o <b>n</b>ot <b>ret</b>ry <b>i</b>n <b>lock</b>step. <b>D</b>o <b>n</b>ot <b>ret</b>ry 4xx <b>valid</b>ation <b>err</b>ors; <b>th</b>ey <b>wi</b>ll <b>fa</b>il <b>eve</b>ry <b>ti</b>me.
**Example.** <b>A</b> DynamoDB <b>wri</b>te <b>i</b>s <b>throt</b>tled; <b>wa</b>it <b>abo</b>ut 1 <b>s</b>, <b>ret</b>ry; <b>throt</b>tled <b>aga</b>in; <b>wa</b>it <b>abo</b>ut 2 <b>s</b>, <b>ret</b>ry.
**Where in AWS.** <b>T</b>he SDKs <b>ret</b>ry <b>automat</b>ically (<b>config</b>urable <b>m</b>ax <b>atte</b>mpts <b>a</b>nd <b>mo</b>de `standard` / `adaptive`); <b>St</b>ep <b>Funct</b>ions `Retry` <b>blo</b>cks <b>u</b>se `BackoffRate` <b>a</b>nd `JitterStrategy`; <b>Lam</b>bda <b>asy</b>nc <b>retr</b>ies.

### Timeouts and circuit breakers
**What it is.** <b>A</b> **timeout** <b>i</b>s <b>t</b>he <b>maxi</b>mum <b>ti</b>me <b>y</b>ou <b>wa</b>it <b>f</b>or <b>a</b> <b>ca</b>ll <b>bef</b>ore <b>giv</b>ing <b>u</b>p (<b>with</b>out <b>o</b>ne, <b>a</b> <b>hu</b>ng <b>ca</b>ll <b>blo</b>cks <b>y</b>ou <b>fore</b>ver). <b>A</b> **circuit breaker** <b>sto</b>ps <b>call</b>ing <b>a</b> <b>fail</b>ing <b>depen</b>dency <b>f</b>or <b>a</b> <b>whi</b>le (<b>li</b>ke <b>a</b>n <b>elect</b>rical <b>brea</b>ker <b>trip</b>ping) <b>s</b>o <b>i</b>t <b>c</b>an <b>reco</b>ver <b>a</b>nd <b>s</b>o <b>y</b>ou <b>fa</b>il <b>fa</b>st.
**Example.** <b>Cal</b>ls <b>t</b>o <b>a</b> <b>paym</b>ent API <b>ti</b>me <b>o</b>ut <b>aft</b>er 3 <b>s</b>; <b>aft</b>er 5 <b>fail</b>ures <b>i</b>n <b>a</b> <b>r</b>ow <b>t</b>he <b>brea</b>ker <b>ope</b>ns <b>f</b>or 30 <b>s</b> <b>a</b>nd <b>t</b>he <b>a</b>pp <b>retu</b>rns <b>a</b> <b>fall</b>back <b>immedi</b>ately.
**Where in AWS.** SDK <b>conn</b>ect/<b>re</b>ad <b>time</b>outs, <b>Lam</b>bda <b>time</b>out (<b>m</b>ax 15 <b>m</b>in), API <b>Gate</b>way 29 <b>s</b> <b>lim</b>it, ECS **deployment circuit breaker** (<b>rol</b>ls <b>ba</b>ck <b>a</b> <b>deplo</b>yment <b>who</b>se <b>tas</b>ks <b>ke</b>ep <b>fail</b>ing).

### Graceful degradation
**What it is.** <b>Wh</b>en <b>a</b> <b>depen</b>dency <b>fai</b>ls, <b>ke</b>ep <b>serv</b>ing <b>a</b> <b>redu</b>ced <b>exper</b>ience (<b>cac</b>hed <b>o</b>r <b>defa</b>ult <b>da</b>ta) <b>inst</b>ead <b>o</b>f <b>fail</b>ing <b>compl</b>etely.
**Example.** <b>T</b>he "<b>recomm</b>ended <b>f</b>or <b>y</b>ou" <b>pan</b>el <b>sho</b>ws <b>popu</b>lar <b>ite</b>ms <b>wh</b>en <b>t</b>he <b>recomme</b>ndation <b>serv</b>ice <b>i</b>s <b>do</b>wn; <b>chec</b>kout <b>sti</b>ll <b>wor</b>ks.
**Where in AWS.** CloudFront `stale-if-error`, ElastiCache <b>fallb</b>acks, AppConfig <b>feat</b>ure <b>fla</b>gs <b>t</b>o <b>swi</b>tch <b>o</b>ff <b>n</b>on-<b>crit</b>ical <b>feat</b>ures, SQS <b>buffe</b>ring.

### Serialization
**What it is.** **Serialization** <b>conv</b>erts <b>a</b>n <b>i</b>n-<b>mem</b>ory <b>obj</b>ect <b>in</b>to <b>te</b>xt <b>o</b>r <b>byt</b>es <b>th</b>at <b>c</b>an <b>b</b>e <b>se</b>nt <b>o</b>r <b>sto</b>red; **deserialization** <b>conv</b>erts <b>i</b>t <b>ba</b>ck. <b>Diffe</b>rent <b>serv</b>ices <b>exp</b>ect <b>diffe</b>rent <b>form</b>ats.
**Example.** <b>A</b> <b>Pyt</b>hon <b>di</b>ct <b>beco</b>mes <b>t</b>he JavaScript <b>Obj</b>ect <b>Nota</b>tion (JSON) <b>str</b>ing `{"id": 1}` <b>t</b>o <b>se</b>nd <b>ov</b>er HTTP, <b>th</b>en <b>i</b>s <b>par</b>sed <b>ba</b>ck <b>o</b>n <b>arri</b>val. DynamoDB's <b>l</b>ow-<b>lev</b>el API <b>wan</b>ts <b>typ</b>ed JSON <b>su</b>ch <b>a</b>s `{"N": "5"}` <b>f</b>or <b>t</b>he <b>num</b>ber 5.
**Where in AWS.** <b>Lam</b>bda <b>eve</b>nts <b>a</b>nd API <b>bod</b>ies (JSON <b>stri</b>ngs <b>y</b>ou <b>mu</b>st <b>par</b>se), SQS <b>bod</b>ies, <b>Kine</b>sis <b>da</b>ta (base64), DynamoDB <b>typ</b>ed JSON (<b>docu</b>ment <b>clie</b>nts <b>conv</b>ert <b>f</b>or <b>y</b>ou), <b>Av</b>ro/<b>Prot</b>obuf (<b>comp</b>act <b>bin</b>ary <b>form</b>ats <b>wi</b>th <b>sche</b>mas) <b>wi</b>th <b>Kaf</b>ka <b>a</b>nd <b>sch</b>ema <b>regis</b>tries.

### Base64
**What it is.** <b>A</b> <b>w</b>ay <b>t</b>o <b>wri</b>te <b>bin</b>ary <b>byt</b>es <b>usi</b>ng <b>on</b>ly <b>pla</b>in <b>te</b>xt <b>chara</b>cters, <b>s</b>o <b>bin</b>ary <b>c</b>an <b>tra</b>vel <b>thro</b>ugh <b>te</b>xt-<b>on</b>ly <b>chan</b>nels <b>su</b>ch <b>a</b>s JSON. <b>I</b>t <b>mak</b>es <b>da</b>ta <b>abo</b>ut <b>a</b> <b>thi</b>rd <b>big</b>ger <b>a</b>nd <b>i</b>s **not** <b>encry</b>ption.
**Example.** <b>T</b>he <b>byt</b>es <b>o</b>f <b>a</b>n <b>ima</b>ge <b>bec</b>ome `iVBORw0KGgo...` <b>ins</b>ide <b>a</b> JSON <b>fie</b>ld.
**Where in AWS.** <b>Kine</b>sis <b>reco</b>rds <b>deliv</b>ered <b>t</b>o <b>Lam</b>bda, <b>Fire</b>hose <b>transfo</b>rmation <b>reco</b>rds, API <b>Gate</b>way <b>bin</b>ary <b>bod</b>ies (`isBase64Encoded`), KMS `CiphertextBlob` <b>i</b>n <b>t</b>he CLI, `--log-type Tail` <b>out</b>put. <b>Dec</b>ode <b>bef</b>ore <b>u</b>se.

### Environment variables and configuration
**What it is.** <b>Val</b>ues <b>han</b>ded <b>t</b>o <b>t</b>he <b>a</b>pp <b>a</b>t <b>r</b>un <b>ti</b>me (<b>tab</b>le <b>na</b>me, <b>sta</b>ge <b>na</b>me, <b>feat</b>ure <b>fla</b>gs) <b>inst</b>ead <b>o</b>f <b>bei</b>ng <b>writ</b>ten <b>in</b>to <b>t</b>he <b>co</b>de, <b>s</b>o <b>t</b>he <b>sa</b>me <b>bui</b>ld <b>ru</b>ns <b>i</b>n <b>d</b>ev <b>a</b>nd <b>pr</b>od. <b>Secr</b>ets <b>bel</b>ong <b>i</b>n <b>Secr</b>ets <b>Mana</b>ger/<b>Param</b>eter <b>Sto</b>re, <b>n</b>ot <b>pla</b>in <b>varia</b>bles.
**Example.** `TABLE_NAME=orders-dev` <b>i</b>n <b>d</b>ev <b>a</b>nd `orders-prod` <b>i</b>n <b>pr</b>od, <b>sa</b>me <b>co</b>de.
**Where in AWS.** <b>Lam</b>bda <b>enviro</b>nment <b>varia</b>bles (4 KB <b>tot</b>al), ECS <b>ta</b>sk <b>defin</b>ition `environment`/`secrets`, <b>Param</b>eter <b>Sto</b>re, AppConfig, API <b>Gate</b>way <b>sta</b>ge <b>varia</b>bles.

### Dependency management and packaging
**What it is.** <b>Yo</b>ur <b>co</b>de <b>us</b>es <b>libra</b>ries <b>fr</b>om <b>oth</b>ers (**dependencies**) <b>lis</b>ted <b>i</b>n <b>a</b> <b>mani</b>fest (`requirements.txt`, `package.json`, `pom.xml`). <b>A</b> **deployment artifact** <b>bund</b>les <b>co</b>de <b>pl</b>us <b>depend</b>encies (<b>z</b>ip, JAR, <b>conta</b>iner <b>ima</b>ge). <b>Lo</b>ck <b>exa</b>ct <b>vers</b>ions <b>s</b>o <b>bui</b>lds <b>a</b>re <b>repea</b>table.
**Example.** `npm ci` <b>inst</b>alls <b>exac</b>tly <b>wh</b>at `package-lock.json` <b>sa</b>ys, <b>th</b>en <b>t</b>he <b>res</b>ult <b>i</b>s <b>zip</b>ped <b>f</b>or <b>Lam</b>bda.
**Where in AWS.** <b>Lam</b>bda <b>zi</b>ps <b>a</b>nd <b>lay</b>ers (250 MB <b>unzi</b>pped), <b>conta</b>iner <b>ima</b>ges <b>i</b>n ECR, CodeArtifact (<b>priv</b>ate <b>pack</b>age <b>repos</b>itory), CodeBuild <b>insta</b>lling <b>depend</b>encies.

### Containers and images
**What it is.** <b>A</b>n **image** <b>pack</b>ages <b>a</b>n <b>a</b>pp, <b>i</b>ts <b>runt</b>ime <b>a</b>nd <b>libra</b>ries (<b>bui</b>lt <b>fr</b>om <b>a</b> **Dockerfile** <b>rec</b>ipe); <b>a</b> **container** <b>i</b>s <b>a</b> <b>runn</b>ing <b>inst</b>ance <b>o</b>f <b>a</b>n <b>ima</b>ge, <b>isol</b>ated <b>fr</b>om <b>oth</b>er <b>conta</b>iners. <b>Ima</b>ges <b>li</b>ve <b>i</b>n <b>regis</b>tries <b>a</b>nd <b>a</b>re <b>ident</b>ified <b>b</b>y **tags** (`v1.4.2`, `latest`; <b>mova</b>ble <b>lab</b>els) <b>a</b>nd **digests** (`sha256:...`; <b>t</b>he <b>exa</b>ct <b>cont</b>ent <b>ha</b>sh).
**Example.** `docker build -t myapp:1.4.2 .` <b>th</b>en `docker run myapp:1.4.2`.
**Where in AWS.** <b>Ama</b>zon ECR (<b>regi</b>stry), ECS <b>a</b>nd EKS (<b>r</b>un <b>conta</b>iners), <b>Farg</b>ate (<b>serve</b>rless <b>conta</b>iners), <b>Lam</b>bda <b>conta</b>iner <b>ima</b>ges (<b>u</b>p <b>t</b>o 10 GB), <b>A</b>pp <b>Run</b>ner, CodeBuild.

---

## Data concepts

### Relational vs NoSQL
**What it is.** **Relational** <b>datab</b>ases <b>sto</b>re <b>da</b>ta <b>i</b>n <b>tab</b>les <b>wi</b>th <b>fix</b>ed <b>colu</b>mns, <b>li</b>nk <b>th</b>em <b>wi</b>th <b>joi</b>ns, <b>que</b>ry <b>wi</b>th <b>Struc</b>tured <b>Que</b>ry <b>Lang</b>uage (SQL) <b>a</b>nd <b>supp</b>ort <b>mul</b>ti-<b>tab</b>le <b>transa</b>ctions. **NoSQL** ("<b>n</b>ot <b>on</b>ly SQL") <b>k</b>ey-<b>val</b>ue/<b>docu</b>ment <b>datab</b>ases <b>sto</b>re <b>ite</b>ms <b>y</b>ou <b>lo</b>ok <b>u</b>p <b>b</b>y <b>k</b>ey, <b>wi</b>th <b>flex</b>ible <b>attri</b>butes, <b>scal</b>ing <b>ve</b>ry <b>wi</b>de, <b>a</b>nd <b>y</b>ou <b>des</b>ign <b>t</b>he <b>tab</b>les <b>aro</b>und <b>t</b>he <b>quer</b>ies <b>y</b>ou <b>ne</b>ed.
**Example.** <b>Relat</b>ional: "<b>a</b>ll <b>ord</b>ers <b>joi</b>ned <b>wi</b>th <b>cust</b>omer <b>nam</b>es, <b>sor</b>ted <b>b</b>y <b>da</b>te". NoSQL: "<b>g</b>et <b>t</b>he <b>ord</b>er <b>wi</b>th ID 123" <b>i</b>n <b>a</b> <b>f</b>ew <b>millis</b>econds <b>a</b>t <b>a</b>ny <b>sca</b>le.
**Where in AWS.** <b>Relat</b>ional: <b>Relat</b>ional <b>Data</b>base <b>Serv</b>ice (RDS), <b>Aur</b>ora. NoSQL: DynamoDB. <b>Al</b>so ElastiCache (<b>i</b>n-<b>mem</b>ory), OpenSearch (<b>sea</b>rch).

### Partition key and cardinality
**What it is.** DynamoDB <b>spre</b>ads <b>da</b>ta <b>acr</b>oss <b>serv</b>ers (**partitions**) <b>b</b>y <b>hash</b>ing <b>ea</b>ch <b>it</b>em's **partition key**. **Cardinality** <b>i</b>s <b>t</b>he <b>num</b>ber <b>o</b>f <b>dist</b>inct <b>val</b>ues: **high cardinality** (<b>li</b>ke `userId`) <b>spre</b>ads <b>lo</b>ad <b>eve</b>nly; **low cardinality** (<b>li</b>ke `status` <b>wi</b>th 3 <b>val</b>ues) <b>pil</b>es <b>traf</b>fic <b>o</b>n <b>a</b> <b>f</b>ew <b>parti</b>tions, <b>crea</b>ting **hot partitions** <b>a</b>nd <b>throt</b>tling.
**Example.** <b>Key</b>ing <b>ord</b>ers <b>b</b>y `orderId` <b>i</b>s <b>ev</b>en; <b>key</b>ing <b>b</b>y `date` <b>sen</b>ds <b>a</b>ll <b>o</b>f <b>tod</b>ay's <b>wri</b>tes <b>t</b>o <b>o</b>ne <b>parti</b>tion.
**Where in AWS.** DynamoDB <b>tab</b>les <b>a</b>nd <b>inde</b>xes, <b>Kine</b>sis <b>parti</b>tion <b>ke</b>ys (<b>h</b>ot <b>sha</b>rds), CloudWatch <b>met</b>ric <b>dimen</b>sions (<b>hi</b>gh <b>cardin</b>ality = <b>ma</b>ny <b>bill</b>able <b>metr</b>ics).

### Read consistency
**What it is.** <b>Da</b>ta <b>i</b>s <b>sto</b>red <b>o</b>n <b>seve</b>ral <b>nod</b>es. <b>A</b>n **eventually consistent** <b>re</b>ad <b>m</b>ay <b>brie</b>fly <b>ret</b>urn <b>slig</b>htly <b>sta</b>le <b>da</b>ta (<b>chea</b>per, <b>defa</b>ult). <b>A</b> **strongly consistent** <b>re</b>ad <b>alw</b>ays <b>retu</b>rns <b>t</b>he <b>lat</b>est <b>commi</b>tted <b>wri</b>te (<b>cos</b>ts <b>dou</b>ble, <b>slig</b>htly <b>slo</b>wer, <b>n</b>ot <b>avail</b>able <b>o</b>n <b>Glo</b>bal <b>Secon</b>dary <b>Inde</b>xes).
**Example.** <b>Wri</b>te <b>a</b> <b>prof</b>ile <b>upd</b>ate <b>a</b>nd <b>re</b>ad <b>immedi</b>ately: <b>even</b>tual <b>m</b>ay <b>sh</b>ow <b>t</b>he <b>o</b>ld <b>val</b>ue <b>f</b>or <b>a</b> <b>mom</b>ent; <b>str</b>ong <b>sho</b>ws <b>t</b>he <b>n</b>ew <b>o</b>ne.
**Where in AWS.** DynamoDB (`ConsistentRead=true`), DAX (<b>even</b>tual <b>on</b>ly), RDS <b>re</b>ad <b>repl</b>icas (<b>replic</b>ation <b>l</b>ag), S3 (<b>stro</b>ngly <b>consi</b>stent <b>n</b>ow).

### Caching
**What it is.** <b>Keep</b>ing <b>frequ</b>ently <b>re</b>ad <b>da</b>ta <b>i</b>n <b>fa</b>st <b>mem</b>ory <b>o</b>r <b>ne</b>ar <b>use</b>rs <b>s</b>o <b>repe</b>ated <b>rea</b>ds <b>sk</b>ip <b>sl</b>ow <b>wo</b>rk. <b>Strat</b>egies: **lazy loading / cache-aside** (<b>fi</b>ll <b>o</b>n <b>a</b> <b>mi</b>ss), **write-through** (<b>upd</b>ate <b>t</b>he <b>cac</b>he <b>o</b>n <b>eve</b>ry <b>wri</b>te), <b>pl</b>us **Time To Live (TTL)** <b>exp</b>iry. <b>T</b>he <b>tra</b>de-<b>o</b>ff <b>i</b>s <b>spe</b>ed <b>ver</b>sus <b>stale</b>ness.
**Example.** <b>Cac</b>he <b>a</b> <b>prod</b>uct <b>pa</b>ge's <b>data</b>base <b>que</b>ry <b>f</b>or 60 <b>seco</b>nds; <b>t</b>he <b>fir</b>st <b>requ</b>est <b>i</b>s <b>sl</b>ow, <b>t</b>he <b>ne</b>xt <b>thous</b>ands <b>a</b>re <b>inst</b>ant.
**Where in AWS.** ElastiCache, DynamoDB <b>Accele</b>rator (DAX), CloudFront, API <b>Gate</b>way <b>cach</b>ing, <b>i</b>n-<b>mem</b>ory <b>varia</b>bles <b>i</b>n <b>Lam</b>bda.

### TTL and data lifecycle
**What it is.** **Time to live**: <b>da</b>ta <b>automat</b>ically <b>expi</b>res <b>aft</b>er <b>a</b> <b>s</b>et <b>ti</b>me. **Lifecycle policies** <b>mo</b>ve <b>o</b>r <b>del</b>ete <b>da</b>ta <b>a</b>s <b>i</b>t <b>ag</b>es, <b>s</b>o <b>stor</b>age <b>a</b>nd <b>lo</b>gs <b>d</b>o <b>n</b>ot <b>gr</b>ow <b>fore</b>ver.
**Example.** <b>Del</b>ete <b>log</b>in <b>sess</b>ions 24 <b>hou</b>rs <b>aft</b>er <b>crea</b>tion; <b>mo</b>ve <b>lo</b>gs <b>t</b>o <b>chea</b>per <b>stor</b>age <b>aft</b>er 30 <b>da</b>ys.
**Where in AWS.** DynamoDB TTL (<b>epo</b>ch-<b>seco</b>nds <b>attri</b>bute), ElastiCache <b>k</b>ey <b>exp</b>iry, S3 <b>Lifec</b>ycle <b>rul</b>es, CloudWatch <b>Lo</b>gs <b>reten</b>tion, ECR <b>lifec</b>ycle <b>poli</b>cies, SQS/<b>Kine</b>sis <b>reten</b>tion.

### Streaming data
**What it is.** <b>Conti</b>nuous <b>flo</b>ws <b>o</b>f <b>sma</b>ll <b>reco</b>rds (<b>cli</b>cks, <b>sen</b>sor <b>read</b>ings, <b>l</b>og <b>lin</b>es) <b>proce</b>ssed <b>a</b>s <b>th</b>ey <b>arr</b>ive, <b>ke</b>pt <b>i</b>n <b>ord</b>er <b>p</b>er <b>k</b>ey <b>a</b>nd <b>reta</b>ined <b>f</b>or <b>a</b> <b>whi</b>le <b>s</b>o <b>seve</b>ral <b>consu</b>mers <b>c</b>an <b>re</b>ad <b>a</b>nd <b>rep</b>lay <b>th</b>em.
**Example.** <b>A</b> <b>str</b>eam <b>o</b>f <b>pa</b>ge-<b>cli</b>ck <b>eve</b>nts <b>fee</b>ds <b>a</b> <b>li</b>ve <b>dashb</b>oard <b>a</b>nd <b>a</b> <b>fra</b>ud <b>dete</b>ctor <b>a</b>t <b>on</b>ce.
**Where in AWS.** <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams, <b>Da</b>ta <b>Fire</b>hose (<b>deli</b>very), DynamoDB <b>Stre</b>ams, <b>Mana</b>ged <b>Strea</b>ming <b>f</b>or <b>Apa</b>che <b>Kaf</b>ka (MSK).

---

## Security concepts

### Authentication vs authorization
**What it is.** **Authentication** <b>answ</b>ers "<b>w</b>ho <b>a</b>re <b>y</b>ou?" (<b>pass</b>word, <b>tok</b>en, <b>ke</b>ys, <b>certif</b>icate). **Authorization** <b>answ</b>ers "<b>wh</b>at <b>m</b>ay <b>y</b>ou <b>d</b>o?" (<b>permis</b>sions, <b>poli</b>cies, <b>sco</b>pes, <b>gro</b>ups).
**Example.** <b>Sign</b>ing <b>i</b>n <b>wi</b>th <b>a</b> <b>pass</b>word <b>authent</b>icates <b>y</b>ou; <b>t</b>he <b>a</b>pp <b>th</b>en <b>che</b>cks <b>whet</b>her <b>yo</b>ur <b>ro</b>le <b>m</b>ay <b>del</b>ete <b>reco</b>rds.
**Where in AWS.** <b>Authent</b>ication: <b>Cogn</b>ito <b>us</b>er <b>poo</b>ls, IAM <b>Iden</b>tity <b>Cen</b>ter, SigV4. <b>Authori</b>zation: <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement (IAM) <b>poli</b>cies, <b>reso</b>urce <b>poli</b>cies, <b>Lam</b>bda <b>author</b>izers, <b>Cogn</b>ito <b>sco</b>pes.

### Principal, policy and least privilege
**What it is.** <b>A</b> **principal** <b>i</b>s <b>whoe</b>ver <b>mak</b>es <b>a</b> <b>requ</b>est (<b>us</b>er, <b>ro</b>le, <b>serv</b>ice). <b>A</b> **policy** <b>i</b>s <b>a</b> JSON <b>docu</b>ment <b>allo</b>wing <b>o</b>r <b>deny</b>ing <b>acti</b>ons <b>o</b>n <b>resou</b>rces. **Least privilege** <b>mea</b>ns <b>gran</b>ting <b>on</b>ly <b>wh</b>at <b>i</b>s <b>nee</b>ded, <b>noth</b>ing <b>mo</b>re.
**Example.** <b>A</b> <b>func</b>tion <b>th</b>at <b>on</b>ly <b>rea</b>ds <b>o</b>ne DynamoDB <b>tab</b>le <b>ge</b>ts `dynamodb:GetItem` <b>o</b>n <b>th</b>at <b>tab</b>le's ARN, <b>n</b>ot `dynamodb:*` <b>o</b>n <b>every</b>thing.
**Where in AWS.** IAM <b>use</b>rs/<b>rol</b>es/<b>poli</b>cies, <b>reso</b>urce-<b>bas</b>ed <b>poli</b>cies, <b>permis</b>sions <b>bound</b>aries, <b>Serv</b>ice <b>Cont</b>rol <b>Poli</b>cies, IAM <b>Acc</b>ess <b>Anal</b>yzer.

### Temporary credentials
**What it is.** <b>A</b> <b>sho</b>rt-<b>liv</b>ed <b>acc</b>ess <b>k</b>ey, <b>sec</b>ret <b>a</b>nd **session token** <b>iss</b>ued <b>b</b>y <b>Secu</b>rity <b>Tok</b>en <b>Serv</b>ice (STS) <b>wh</b>en <b>y</b>ou <b>ass</b>ume <b>a</b> <b>ro</b>le. <b>Th</b>ey <b>exp</b>ire <b>automat</b>ically, <b>s</b>o <b>a</b> <b>le</b>ak <b>i</b>s <b>ti</b>me-<b>limi</b>ted.
**Example.** <b>A</b> <b>Lam</b>bda <b>func</b>tion <b>rece</b>ives <b>creden</b>tials <b>val</b>id <b>f</b>or <b>a</b> <b>f</b>ew <b>hou</b>rs, <b>inje</b>cted <b>f</b>or <b>y</b>ou; <b>y</b>ou <b>nev</b>er <b>sto</b>re <b>a</b> <b>k</b>ey.
**Where in AWS.** IAM <b>rol</b>es <b>f</b>or <b>Lam</b>bda/EC2/ECS/EKS, `AssumeRole`, IAM <b>Iden</b>tity <b>Cen</b>ter CLI <b>creden</b>tials, <b>Cogn</b>ito <b>iden</b>tity <b>poo</b>ls. SDKs <b>fi</b>nd <b>th</b>em <b>automat</b>ically <b>v</b>ia <b>t</b>he <b>crede</b>ntial <b>prov</b>ider <b>cha</b>in.

### Federation, OAuth 2.0, OIDC, SAML and JWT
**What it is.** **Federation** <b>mea</b>ns <b>trus</b>ting <b>a</b>n <b>exis</b>ting <b>iden</b>tity <b>prov</b>ider (<b>Goo</b>gle, <b>a</b> <b>corpo</b>rate <b>direc</b>tory) <b>inst</b>ead <b>o</b>f <b>crea</b>ting <b>n</b>ew <b>passw</b>ords. **Open Authorization (OAuth) 2.0** <b>iss</b>ues **access tokens** <b>wi</b>th **scopes** <b>f</b>or <b>deleg</b>ated <b>acc</b>ess. **OpenID Connect (OIDC)** <b>ad</b>ds <b>a</b>n <b>iden</b>tity <b>lay</b>er <b>o</b>n OAuth <b>wi</b>th **ID tokens**. **Security Assertion Markup Language (SAML) 2.0** <b>i</b>s XML-<b>bas</b>ed <b>enter</b>prise <b>sin</b>gle <b>si</b>gn-<b>o</b>n. <b>A</b> **JWT (JSON Web Token)** <b>i</b>s <b>a</b> <b>sig</b>ned <b>tok</b>en `header.payload.signature` <b>carr</b>ying <b>cla</b>ims (`sub`, `iss`, `aud`, `exp`); <b>ver</b>ify <b>t</b>he <b>signa</b>ture <b>wi</b>th <b>t</b>he <b>iss</b>uer's <b>pub</b>lic <b>ke</b>ys (JWKS) <b>a</b>nd <b>che</b>ck <b>exp</b>iry <b>a</b>nd <b>audi</b>ence.
**Example.** "<b>Si</b>gn <b>i</b>n <b>wi</b>th <b>Goo</b>gle" <b>retu</b>rns <b>a</b> JWT <b>yo</b>ur <b>back</b>end <b>veri</b>fies <b>bef</b>ore <b>trus</b>ting <b>i</b>t.
**Where in AWS.** <b>Cogn</b>ito <b>us</b>er/<b>iden</b>tity <b>poo</b>ls, API <b>Gate</b>way JWT <b>a</b>nd <b>Cogn</b>ito <b>author</b>izers, IAM OIDC/SAML <b>provi</b>ders (<b>e</b>.<b>g</b>. GitHub <b>Acti</b>ons <b>t</b>o AWS), IAM <b>Iden</b>tity <b>Cen</b>ter.

### MFA
**What it is.** <b>Mul</b>ti-<b>fac</b>tor <b>authent</b>ication <b>requ</b>ires <b>t</b>wo <b>kin</b>ds <b>o</b>f <b>pro</b>of: <b>somet</b>hing <b>y</b>ou <b>kn</b>ow (<b>pass</b>word) <b>pl</b>us <b>somet</b>hing <b>y</b>ou <b>ha</b>ve (<b>authent</b>icator <b>co</b>de, <b>secu</b>rity <b>k</b>ey, <b>pass</b>key).
**Example.** <b>Aft</b>er <b>ente</b>ring <b>a</b> <b>pass</b>word <b>y</b>ou <b>ty</b>pe <b>t</b>he 6-<b>dig</b>it <b>co</b>de <b>fr</b>om <b>yo</b>ur <b>pho</b>ne <b>a</b>pp.
**Where in AWS.** IAM <b>us</b>er MFA, <b>Cogn</b>ito <b>us</b>er <b>po</b>ol MFA (TOTP, SMS, <b>ema</b>il), `aws:MultiFactorAuthPresent` <b>pol</b>icy <b>condi</b>tion, `sts:GetSessionToken` <b>wi</b>th <b>a</b> <b>tok</b>en <b>co</b>de.

### Encryption at rest and in transit, symmetric and asymmetric
**What it is.** **At rest**: <b>sto</b>red <b>da</b>ta <b>i</b>s <b>scram</b>bled. **In transit**: <b>da</b>ta <b>mov</b>ing <b>ov</b>er <b>a</b> <b>netw</b>ork <b>i</b>s <b>prote</b>cted <b>b</b>y TLS/<b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol <b>Sec</b>ure (HTTPS). **Symmetric** <b>encry</b>ption <b>us</b>es <b>o</b>ne <b>k</b>ey <b>t</b>o <b>lo</b>ck <b>a</b>nd <b>unl</b>ock (AES; <b>fa</b>st). **Asymmetric** <b>us</b>es <b>a</b> <b>pub</b>lic/<b>priv</b>ate <b>k</b>ey <b>pa</b>ir (<b>Riv</b>est–<b>Sha</b>mir–<b>Adle</b>man [RSA] / <b>Elli</b>ptic <b>Cur</b>ve <b>Crypto</b>graphy [ECC]) <b>f</b>or <b>encry</b>ption <b>o</b>r <b>digi</b>tal <b>signa</b>tures.
**Example.** <b>A</b> <b>data</b>base <b>di</b>sk <b>i</b>s <b>encry</b>pted <b>wi</b>th AES; <b>a</b> <b>brow</b>ser <b>reac</b>hes <b>a</b> <b>si</b>te <b>ov</b>er HTTPS.
**Where in AWS.** KMS <b>ke</b>ys (<b>symme</b>tric <b>defa</b>ult, <b>asymm</b>etric <b>opt</b>ion) <b>beh</b>ind S3, DynamoDB, RDS, EBS <b>encry</b>ption; TLS <b>o</b>n <b>a</b>ll API <b>endpo</b>ints, ALB <b>liste</b>ners <b>a</b>nd CloudFront; ACM <b>certif</b>icates.

### Envelope encryption
**What it is.** <b>Encr</b>ypt <b>t</b>he <b>da</b>ta <b>wi</b>th <b>a</b> **data key**; <b>encr</b>ypt <b>th</b>at <b>da</b>ta <b>k</b>ey <b>wi</b>th <b>a</b> **KMS key**; <b>sto</b>re <b>t</b>he <b>encry</b>pted <b>da</b>ta <b>k</b>ey <b>bes</b>ide <b>t</b>he <b>da</b>ta. KMS <b>on</b>ly <b>hand</b>les <b>sma</b>ll <b>ite</b>ms (4 KB), <b>s</b>o <b>th</b>is <b>le</b>ts <b>y</b>ou <b>prot</b>ect <b>a</b>ny <b>si</b>ze <b>whi</b>le <b>t</b>he <b>mas</b>ter <b>k</b>ey <b>nev</b>er <b>lea</b>ves KMS.
**Example.** <b>Encr</b>ypt <b>a</b> 50 MB <b>fi</b>le <b>loca</b>lly <b>wi</b>th <b>a</b> <b>fre</b>sh <b>da</b>ta <b>k</b>ey, <b>th</b>en <b>ke</b>ep <b>on</b>ly <b>t</b>he <b>encry</b>pted <b>da</b>ta <b>k</b>ey <b>ne</b>xt <b>t</b>o <b>t</b>he <b>fi</b>le.
**Where in AWS.** KMS `GenerateDataKey` / `Decrypt`, <b>t</b>he AWS <b>Encry</b>ption SDK, S3 SSE-KMS <b>a</b>nd <b>Buc</b>ket <b>Ke</b>ys (<b>do</b>ne <b>f</b>or <b>y</b>ou).

### Client-side vs server-side encryption
**What it is.** **Server-side**: <b>t</b>he <b>serv</b>ice <b>encr</b>ypts <b>da</b>ta <b>aft</b>er <b>recei</b>ving <b>i</b>t (<b>a</b>nd <b>decr</b>ypts <b>o</b>n <b>re</b>ad). **Client-side**: <b>yo</b>ur <b>a</b>pp <b>encr</b>ypts <b>bef</b>ore <b>send</b>ing, <b>s</b>o <b>t</b>he <b>serv</b>ice <b>on</b>ly <b>ev</b>er <b>se</b>es <b>ciphe</b>rtext.
**Example.** S3 SSE-KMS (<b>ser</b>ver-<b>si</b>de) <b>ver</b>sus <b>encry</b>pting <b>a</b> <b>fi</b>le <b>i</b>n <b>yo</b>ur <b>a</b>pp <b>bef</b>ore <b>upl</b>oad (<b>cli</b>ent-<b>si</b>de).
**Where in AWS.** S3 SSE-S3/SSE-KMS/SSE-<b>C</b>, DynamoDB/RDS <b>encry</b>ption (<b>ser</b>ver-<b>si</b>de); AWS <b>Encry</b>ption SDK, <b>Ama</b>zon S3 <b>Encry</b>ption <b>Cli</b>ent, AWS <b>Data</b>base <b>Encry</b>ption SDK (<b>cli</b>ent-<b>si</b>de).

### Certificates and SSH keys
**What it is.** <b>A</b> **Transport Layer Security (TLS) certificate** <b>i</b>s <b>a</b> <b>digi</b>tal ID <b>bind</b>ing <b>a</b> <b>dom</b>ain <b>na</b>me <b>t</b>o <b>a</b> <b>pub</b>lic <b>k</b>ey, <b>sig</b>ned <b>b</b>y <b>a</b> <b>Certif</b>icate <b>Autho</b>rity (CA) <b>th</b>at <b>clie</b>nts <b>tru</b>st. <b>A</b> **Secure Shell (SSH) key pair** (<b>priv</b>ate <b>k</b>ey <b>ke</b>pt <b>b</b>y <b>y</b>ou, <b>pub</b>lic <b>k</b>ey <b>pla</b>ced <b>o</b>n <b>t</b>he <b>ser</b>ver) <b>authent</b>icates <b>rem</b>ote <b>log</b>ins.
**Example.** <b>T</b>he <b>padl</b>ock <b>o</b>n `https://example.com` <b>mea</b>ns <b>i</b>ts <b>certif</b>icate <b>w</b>as <b>veri</b>fied; `ssh -i key.pem ec2-user@host` <b>lo</b>gs <b>i</b>n <b>usi</b>ng <b>yo</b>ur <b>priv</b>ate <b>k</b>ey.
**Where in AWS.** AWS <b>Certif</b>icate <b>Mana</b>ger (<b>pub</b>lic <b>cer</b>ts), AWS <b>Priv</b>ate CA (<b>inte</b>rnal <b>cer</b>ts, <b>mut</b>ual TLS), EC2 <b>k</b>ey <b>pai</b>rs, EC2 <b>Inst</b>ance <b>Conn</b>ect <b>a</b>nd <b>Sess</b>ion <b>Mana</b>ger, `ssh-keygen`/`openssl` <b>f</b>or <b>develo</b>pment.

### Hashing and HMAC
**What it is.** **Hashing** (SHA-256) <b>mak</b>es <b>a</b> <b>fix</b>ed-<b>si</b>ze <b>o</b>ne-<b>w</b>ay <b>finger</b>print <b>o</b>f <b>da</b>ta, <b>us</b>ed <b>t</b>o <b>che</b>ck <b>integ</b>rity. <b>A</b> **Hash-based Message Authentication Code (HMAC)** <b>i</b>s <b>a</b> <b>ha</b>sh <b>mix</b>ed <b>wi</b>th <b>a</b> <b>sec</b>ret <b>k</b>ey, <b>prov</b>ing <b>a</b> <b>mess</b>age <b>ca</b>me <b>fr</b>om <b>some</b>one <b>hold</b>ing <b>t</b>he <b>k</b>ey <b>a</b>nd <b>w</b>as <b>n</b>ot <b>alte</b>red.
**Example.** <b>A</b> <b>webh</b>ook <b>incl</b>udes <b>a</b>n HMAC <b>hea</b>der; <b>y</b>ou <b>recom</b>pute <b>i</b>t <b>wi</b>th <b>t</b>he <b>sha</b>red <b>sec</b>ret <b>a</b>nd <b>comp</b>are.
**Where in AWS.** SigV4 <b>signa</b>tures (<b>bui</b>lt <b>o</b>n HMAC), KMS HMAC <b>ke</b>ys (`GenerateMac`/`VerifyMac`), S3 <b>check</b>sums, SQS FIFO <b>cont</b>ent-<b>bas</b>ed <b>dedupli</b>cation, ECR <b>ima</b>ge <b>dige</b>sts.

### PII and PHI, masking and redaction
**What it is.** **Personally Identifiable Information (PII)** <b>ident</b>ifies <b>a</b> <b>per</b>son (<b>na</b>me, <b>ema</b>il, ID <b>numb</b>ers); **Protected Health Information (PHI)** <b>i</b>s <b>hea</b>lth-<b>rela</b>ted. **Masking** <b>hid</b>es <b>pa</b>rt (`***-**-1234`), **redaction** <b>remo</b>ves <b>i</b>t, **tokenization** <b>swa</b>ps <b>i</b>t <b>f</b>or <b>a</b> <b>refer</b>ence.
**Example.** <b>Lo</b>gs <b>sh</b>ow `card: ****1234` <b>inst</b>ead <b>o</b>f <b>t</b>he <b>fu</b>ll <b>num</b>ber.
**Where in AWS.** <b>Mac</b>ie (<b>fin</b>ds PII <b>i</b>n S3), <b>Compr</b>ehend PII <b>detec</b>tion, <b>Bedr</b>ock <b>Guard</b>rails <b>sensi</b>tive-<b>inform</b>ation <b>filt</b>ers, CloudWatch <b>Lo</b>gs <b>da</b>ta <b>prote</b>ction, SNS <b>mess</b>age <b>da</b>ta <b>prote</b>ction, S3 <b>Obj</b>ect <b>Lam</b>bda.

---

## Delivery concepts

### CI/CD
**What it is.** **Continuous integration**: <b>eve</b>ry <b>cha</b>nge <b>i</b>s <b>automat</b>ically <b>bui</b>lt <b>a</b>nd <b>tes</b>ted. **Continuous delivery/deployment**: <b>eve</b>ry <b>pass</b>ing <b>cha</b>nge <b>i</b>s <b>automat</b>ically <b>rele</b>ased <b>t</b>o <b>enviro</b>nments (<b>wi</b>th <b>o</b>r <b>with</b>out <b>a</b> <b>man</b>ual <b>appr</b>oval <b>bef</b>ore <b>produ</b>ction). <b>Toge</b>ther <b>th</b>ey <b>repl</b>ace <b>err</b>or-<b>pro</b>ne <b>man</b>ual <b>rele</b>ases.
**Example.** <b>A</b> <b>pu</b>sh <b>t</b>o `main` <b>trig</b>gers <b>bui</b>ld, <b>tes</b>ts, <b>dep</b>loy <b>t</b>o <b>stag</b>ing, <b>a</b>n <b>appr</b>oval, <b>th</b>en <b>produ</b>ction.
**Where in AWS.** CodePipeline (<b>orches</b>trates), CodeBuild (<b>bui</b>lds/<b>tes</b>ts), CodeDeploy (<b>rol</b>ls <b>o</b>ut), CodeConnections (<b>G</b>it <b>host</b>ing <b>lin</b>ks), CloudFormation/SAM/CDK (<b>infrast</b>ructure).

### Environments and stages
**What it is.** <b>Sepa</b>rate <b>cop</b>ies <b>o</b>f <b>t</b>he <b>a</b>pp (<b>d</b>ev, <b>te</b>st, <b>stag</b>ing, <b>pr</b>od) <b>wi</b>th <b>the</b>ir <b>o</b>wn <b>configu</b>ration <b>a</b>nd <b>da</b>ta, <b>s</b>o <b>chan</b>ges <b>a</b>re <b>veri</b>fied <b>bef</b>ore <b>reac</b>hing <b>re</b>al <b>use</b>rs.
**Example.** <b>A</b> <b>n</b>ew <b>feat</b>ure <b>ru</b>ns <b>i</b>n <b>stag</b>ing <b>agai</b>nst <b>te</b>st <b>da</b>ta <b>bef</b>ore <b>goi</b>ng <b>li</b>ve.
**Where in AWS.** <b>Lam</b>bda <b>alia</b>ses, API <b>Gate</b>way <b>sta</b>ges, ECR <b>ima</b>ge <b>ta</b>gs, <b>Ampl</b>ify <b>bran</b>ches, <b>Copi</b>lot <b>enviro</b>nments, <b>sepa</b>rate AWS <b>acco</b>unts, IaC <b>param</b>eters.

### Unit, integration and end-to-end tests
**What it is.** **Unit**: <b>o</b>ne <b>func</b>tion <b>i</b>n <b>isola</b>tion, <b>wi</b>th <b>depend</b>encies <b>repl</b>aced <b>b</b>y **mocks** (<b>fak</b>es <b>retur</b>ning <b>can</b>ned <b>answ</b>ers). **Integration**: <b>seve</b>ral <b>compo</b>nents <b>toge</b>ther <b>wi</b>th <b>re</b>al <b>serv</b>ices. **End-to-end**: <b>t</b>he <b>who</b>le <b>us</b>er <b>fl</b>ow. **Regression**: <b>r</b>e-<b>runn</b>ing <b>tes</b>ts <b>t</b>o <b>cat</b>ch <b>o</b>ld <b>bu</b>gs <b>retur</b>ning.
**Example.** <b>Un</b>it: <b>te</b>st <b>a</b> <b>pri</b>ce <b>calcu</b>lator <b>wi</b>th <b>a</b> <b>fa</b>ke <b>data</b>base. <b>Integr</b>ation: <b>r</b>un <b>t</b>he <b>func</b>tion <b>agai</b>nst <b>a</b> <b>re</b>al <b>d</b>ev DynamoDB <b>tab</b>le.
**Where in AWS.** `moto`/<b>Stub</b>ber/DynamoDB <b>Loc</b>al <b>f</b>or <b>moc</b>ks, `sam local invoke`, API <b>Gate</b>way <b>mo</b>ck <b>integr</b>ations, CodeBuild <b>te</b>st <b>repo</b>rts, CloudWatch <b>Synth</b>etics <b>cana</b>ries.

### Deployment strategies
**What it is.** <b>Wa</b>ys <b>o</b>f <b>repla</b>cing <b>t</b>he <b>runn</b>ing <b>vers</b>ion: **all-at-once** (<b>ever</b>yone <b>a</b>t <b>on</b>ce; <b>fa</b>st, <b>ris</b>ky), **rolling** (<b>i</b>n <b>batc</b>hes), **immutable** (<b>bra</b>nd-<b>n</b>ew <b>insta</b>nces), **blue/green** (<b>t</b>wo <b>fu</b>ll <b>enviro</b>nments, <b>swi</b>tch <b>traf</b>fic), **canary** (<b>a</b> <b>sma</b>ll <b>perce</b>ntage <b>fir</b>st), **linear** (<b>equ</b>al <b>ste</b>ps). **Rollback** <b>retu</b>rns <b>t</b>o <b>t</b>he <b>prev</b>ious <b>go</b>od <b>vers</b>ion.
**Example.** <b>Can</b>ary: <b>se</b>nd 10% <b>o</b>f <b>traf</b>fic <b>t</b>o <b>t</b>he <b>n</b>ew <b>vers</b>ion <b>f</b>or 5 <b>minu</b>tes, <b>th</b>en <b>t</b>he <b>re</b>st <b>i</b>f <b>ala</b>rms <b>st</b>ay <b>qui</b>et.
**Where in AWS.** CodeDeploy <b>conf</b>igs, <b>Lam</b>bda <b>weig</b>hted <b>alia</b>ses, API <b>Gate</b>way <b>sta</b>ge <b>can</b>ary, ECS <b>roll</b>ing/<b>bl</b>ue-<b>gre</b>en, <b>Elas</b>tic <b>Beans</b>talk <b>poli</b>cies, AppConfig <b>roll</b>outs.

### Infrastructure as Code (IaC)
**What it is.** <b>Defi</b>ning <b>infrast</b>ructure (<b>funct</b>ions, <b>tab</b>les, <b>netw</b>orks) <b>i</b>n <b>templ</b>ates <b>o</b>r <b>co</b>de <b>th</b>at <b>a</b> <b>to</b>ol <b>depl</b>oys, <b>s</b>o <b>enviro</b>nments <b>a</b>re <b>repea</b>table, <b>revie</b>wable <b>a</b>nd <b>versi</b>oned <b>inst</b>ead <b>o</b>f <b>ha</b>nd-<b>bui</b>lt <b>i</b>n <b>t</b>he <b>cons</b>ole.
**Example.** <b>A</b> YAML <b>temp</b>late <b>th</b>at <b>crea</b>tes <b>a</b> <b>Lam</b>bda <b>func</b>tion <b>a</b>nd <b>a</b> DynamoDB <b>tab</b>le; <b>dep</b>loy <b>i</b>t <b>aga</b>in <b>t</b>o <b>g</b>et <b>a</b>n <b>ident</b>ical <b>co</b>py.
**Where in AWS.** CloudFormation, <b>Serve</b>rless <b>Applic</b>ation <b>Mod</b>el (SAM), <b>Clo</b>ud <b>Develo</b>pment <b>K</b>it (CDK), <b>Terra</b>form (<b>thi</b>rd <b>par</b>ty).

### Source control
**What it is.** **Git** <b>tra</b>cks <b>eve</b>ry <b>cha</b>nge <b>t</b>o <b>co</b>de: **commits** (<b>snaps</b>hots), **branches** (<b>para</b>llel <b>lin</b>es <b>o</b>f <b>wo</b>rk), **tags** (<b>rele</b>ase <b>lab</b>els <b>su</b>ch <b>a</b>s `v2.0.1`), **pull requests** (<b>prop</b>osed <b>chan</b>ges <b>revi</b>ewed <b>bef</b>ore <b>mer</b>ge).
**Example.** <b>Wo</b>rk <b>o</b>n <b>a</b> `feature/login` <b>bra</b>nch, <b>op</b>en <b>a</b> <b>pu</b>ll <b>requ</b>est, <b>mer</b>ge <b>t</b>o `main`, <b>t</b>ag `v1.3.0`.
**Where in AWS.** CodeCommit <b>a</b>nd <b>exte</b>rnal <b>G</b>it <b>hos</b>ts <b>v</b>ia CodeConnections; CodePipeline <b>trig</b>gers <b>o</b>n <b>pus</b>hes, <b>ta</b>gs <b>a</b>nd <b>pu</b>ll <b>requ</b>ests; CodeBuild <b>webh</b>ooks; CloudFormation <b>G</b>it <b>sy</b>nc.

### Semantic versioning
**What it is.** <b>Vers</b>ion <b>numb</b>ers `MAJOR.MINOR.PATCH`: <b>maj</b>or = <b>brea</b>king <b>cha</b>nge, <b>min</b>or = <b>n</b>ew <b>backw</b>ards-<b>compa</b>tible <b>feat</b>ure, <b>pat</b>ch = <b>b</b>ug <b>f</b>ix.
**Example.** `2.3.1` <b>t</b>o `2.4.0` <b>ad</b>ds <b>a</b> <b>feat</b>ure; <b>t</b>o `3.0.0` <b>bre</b>aks <b>compati</b>bility.
**Where in AWS.** ECR <b>ima</b>ge <b>ta</b>gs, <b>G</b>it <b>rele</b>ase <b>ta</b>gs, <b>Lam</b>bda <b>lay</b>er/<b>func</b>tion <b>vers</b>ions (<b>pla</b>in <b>inte</b>gers), CodeArtifact <b>pack</b>age <b>vers</b>ions.

---

## Observability concepts

### Logs, metrics and traces
**What it is.** **Logs** <b>a</b>re <b>eve</b>nt <b>reco</b>rds (<b>pre</b>fer **structured** JSON <b>wi</b>th <b>requ</b>est IDs). **Metrics** <b>a</b>re <b>numb</b>ers <b>ov</b>er <b>ti</b>me (<b>late</b>ncy, <b>err</b>or <b>cou</b>nts). **Traces** <b>a</b>re <b>o</b>ne <b>requ</b>est's <b>pa</b>th <b>acr</b>oss <b>serv</b>ices <b>wi</b>th <b>tim</b>ing. <b>Toge</b>ther <b>th</b>ey <b>ans</b>wer <b>wh</b>at <b>bro</b>ke, <b>whe</b>re <b>a</b>nd <b>w</b>hy.
**Example.** <b>A</b> <b>met</b>ric <b>ala</b>rm <b>sa</b>ys <b>err</b>ors <b>spi</b>ked; <b>t</b>he <b>tra</b>ce <b>sho</b>ws <b>t</b>he DynamoDB <b>ca</b>ll <b>i</b>s <b>sl</b>ow; <b>t</b>he <b>l</b>og <b>li</b>ne <b>sho</b>ws `ProvisionedThroughputExceededException`.
**Where in AWS.** CloudWatch <b>Lo</b>gs/<b>Metr</b>ics/<b>Lo</b>gs <b>Insi</b>ghts, AWS <b>X</b>-<b>R</b>ay <b>a</b>nd OpenTelemetry (<b>tra</b>ces), CloudTrail (<b>aud</b>it <b>o</b>f API <b>cal</b>ls).

### Correlation ID
**What it is.** <b>A</b> <b>uni</b>que ID <b>crea</b>ted <b>a</b>t <b>t</b>he <b>sta</b>rt <b>o</b>f <b>a</b> <b>requ</b>est <b>a</b>nd <b>pas</b>sed <b>thro</b>ugh <b>eve</b>ry <b>serv</b>ice <b>i</b>t <b>touc</b>hes, <b>s</b>o <b>lo</b>gs <b>a</b>nd <b>tra</b>ces <b>fr</b>om <b>diffe</b>rent <b>syst</b>ems <b>c</b>an <b>b</b>e <b>joi</b>ned.
**Example.** <b>Sea</b>rch `requestId=abc123` <b>acr</b>oss <b>fi</b>ve <b>serv</b>ices' <b>lo</b>gs <b>t</b>o <b>fol</b>low <b>o</b>ne <b>ord</b>er.
**Where in AWS.** <b>Lam</b>bda `aws_request_id`, API <b>Gate</b>way `$context.requestId`, <b>X</b>-<b>R</b>ay `X-Amzn-Trace-Id` <b>hea</b>der, <b>Power</b>tools <b>Log</b>ger <b>correl</b>ation IDs.

### Health checks, liveness and readiness
**What it is.** <b>Peri</b>odic <b>quest</b>ions <b>t</b>he <b>plat</b>form <b>as</b>ks <b>yo</b>ur <b>a</b>pp. **Liveness**: <b>i</b>s <b>t</b>he <b>proc</b>ess <b>ali</b>ve (<b>rest</b>art <b>i</b>f <b>n</b>ot)? **Readiness**: <b>i</b>s <b>i</b>t <b>rea</b>dy <b>t</b>o <b>rece</b>ive <b>traf</b>fic (<b>fini</b>shed <b>load</b>ing, <b>data</b>base <b>reach</b>able)? <b>Lo</b>ad <b>balan</b>cers <b>a</b>nd <b>Kuber</b>netes <b>u</b>se <b>th</b>em <b>t</b>o <b>rou</b>te <b>a</b>nd <b>rest</b>art.
**Example.** `/health` <b>retu</b>rns 200 <b>i</b>f <b>t</b>he <b>proc</b>ess <b>ru</b>ns; `/ready` <b>retu</b>rns 200 <b>on</b>ly <b>aft</b>er <b>t</b>he <b>cac</b>he <b>i</b>s <b>wa</b>rm.
**Where in AWS.** ELB <b>tar</b>get <b>gro</b>up <b>hea</b>lth <b>che</b>cks, ECS <b>conta</b>iner <b>hea</b>lth <b>che</b>cks, EKS <b>live</b>ness/<b>readi</b>ness/<b>star</b>tup <b>pro</b>bes, <b>Rou</b>te 53 <b>hea</b>lth <b>che</b>cks, CloudWatch <b>Synth</b>etics <b>cana</b>ries.

### Percentiles
**What it is.** p50/p90/p99 <b>late</b>ncy <b>mea</b>ns 50%/90%/99% <b>o</b>f <b>requ</b>ests <b>we</b>re <b>fas</b>ter <b>th</b>an <b>th</b>at <b>val</b>ue. <b>Th</b>ey <b>rev</b>eal <b>t</b>he <b>sl</b>ow <b>ta</b>il <b>th</b>at <b>a</b>n <b>aver</b>age <b>hid</b>es.
**Example.** <b>Aver</b>age 200 <b>m</b>s <b>b</b>ut p99 = 4 <b>s</b> <b>mea</b>ns 1 <b>i</b>n 100 <b>use</b>rs <b>wai</b>ts 4 <b>s</b> <b>o</b>r <b>mo</b>re.
**Where in AWS.** CloudWatch <b>stati</b>stics (`p99`), <b>Lo</b>gs <b>Insi</b>ghts `pct(@duration, 99)`, <b>Lam</b>bda `Duration` p99, ALB `TargetResponseTime`.

### Concurrency, thread pools and connection pools
**What it is.** **Concurrency** <b>i</b>s <b>h</b>ow <b>ma</b>ny <b>requ</b>ests <b>a</b>re <b>hand</b>led <b>a</b>t <b>on</b>ce. <b>A</b> **thread pool** <b>lim</b>its <b>a</b>nd <b>reu</b>ses <b>wor</b>ker <b>thre</b>ads. <b>A</b> **connection pool** <b>reu</b>ses <b>data</b>base <b>connec</b>tions <b>inst</b>ead <b>o</b>f <b>open</b>ing <b>o</b>ne <b>p</b>er <b>requ</b>est (<b>open</b>ing <b>i</b>s <b>sl</b>ow <b>a</b>nd <b>datab</b>ases <b>lim</b>it <b>h</b>ow <b>ma</b>ny).
**Example.** 200 <b>requ</b>ests <b>p</b>er <b>sec</b>ond <b>a</b>t 0.5 <b>s</b> <b>ea</b>ch <b>mea</b>ns <b>abo</b>ut 100 <b>concu</b>rrent <b>requ</b>ests; <b>a</b> <b>po</b>ol <b>o</b>f 20 <b>data</b>base <b>connec</b>tions <b>i</b>s <b>sha</b>red <b>amo</b>ng <b>th</b>em.
**Where in AWS.** <b>Lam</b>bda <b>concur</b>rency (<b>rese</b>rved/<b>provis</b>ioned), EC2/ECS <b>au</b>to <b>scal</b>ing, RDS <b>Pro</b>xy (<b>poo</b>ls <b>connec</b>tions <b>f</b>or <b>Lam</b>bda), SDK HTTP <b>cli</b>ent <b>reu</b>se.

---

## AI concepts for developers

### Foundation model, LLM and tokens
**What it is.** <b>A</b> **foundation model** <b>i</b>s <b>a</b> <b>lar</b>ge <b>p</b>re-<b>trai</b>ned <b>mod</b>el <b>usa</b>ble <b>f</b>or <b>ma</b>ny <b>tas</b>ks; <b>a</b> **Large Language Model (LLM)** <b>i</b>s <b>o</b>ne <b>f</b>or <b>te</b>xt. <b>Inp</b>ut <b>a</b>nd <b>out</b>put <b>a</b>re <b>meas</b>ured <b>i</b>n **tokens** (<b>wo</b>rd <b>pie</b>ces, <b>roug</b>hly 3/4 <b>o</b>f <b>a</b> <b>wo</b>rd); <b>pric</b>ing, <b>lim</b>its <b>a</b>nd <b>late</b>ncy <b>dep</b>end <b>o</b>n <b>tok</b>en <b>cou</b>nts.
**Example.** <b>A</b> 1,000-<b>wo</b>rd <b>pro</b>mpt <b>i</b>s <b>roug</b>hly 1,300 <b>tok</b>ens <b>i</b>n, <b>pl</b>us <b>t</b>he <b>tok</b>ens <b>o</b>f <b>t</b>he <b>ans</b>wer.
**Where in AWS.** <b>Ama</b>zon <b>Bedr</b>ock (<b>Cla</b>ude, <b>No</b>va, <b>Lla</b>ma, <b>Mist</b>ral...), <b>Bedr</b>ock `usage` <b>fie</b>lds <b>repor</b>ting <b>tok</b>en <b>cou</b>nts, <b>tok</b>en-<b>p</b>er-<b>min</b>ute <b>quo</b>tas.

### Prompt, system prompt and inference parameters
**What it is.** <b>T</b>he **prompt** <b>i</b>s <b>t</b>he <b>inp</b>ut <b>t</b>o <b>t</b>he <b>mod</b>el; <b>a</b> **system prompt** <b>se</b>ts <b>stan</b>ding <b>rul</b>es <b>a</b>nd <b>beha</b>vior. **Inference parameters** <b>tu</b>ne <b>gener</b>ation: **temperature** (<b>rando</b>mness), **top-p** (<b>samp</b>ling <b>cut</b>off), **max tokens** (<b>len</b>gth <b>lim</b>it), **stop sequences** (<b>whe</b>re <b>t</b>o <b>st</b>op).
**Example.** <b>Sys</b>tem <b>pro</b>mpt: "<b>Y</b>ou <b>a</b>re <b>a</b> <b>supp</b>ort <b>assis</b>tant; <b>ans</b>wer <b>on</b>ly <b>abo</b>ut <b>o</b>ur <b>prod</b>uct." <b>Temper</b>ature 0 <b>f</b>or <b>consi</b>stent <b>answ</b>ers.
**Where in AWS.** <b>Bedr</b>ock `Converse` (`system`, `inferenceConfig`: `temperature`, `topP`, `maxTokens`, `stopSequences`), <b>Bedr</b>ock <b>Pro</b>mpt <b>manag</b>ement.

### Streaming responses
**What it is.** <b>Retur</b>ning <b>mod</b>el <b>out</b>put <b>pie</b>ce <b>b</b>y <b>pie</b>ce <b>a</b>s <b>i</b>t <b>i</b>s <b>gener</b>ated, <b>s</b>o <b>a</b> <b>us</b>er <b>inter</b>face <b>sho</b>ws <b>wor</b>ds <b>appea</b>ring <b>inst</b>ead <b>o</b>f <b>wait</b>ing <b>f</b>or <b>t</b>he <b>who</b>le <b>ans</b>wer.
**Example.** <b>A</b> <b>chat</b>bot <b>th</b>at <b>typ</b>es <b>i</b>ts <b>rep</b>ly <b>li</b>ve.
**Where in AWS.** <b>Bedr</b>ock `ConverseStream` / `InvokeModelWithResponseStream`, <b>Lam</b>bda <b>resp</b>onse <b>strea</b>ming, API <b>Gate</b>way WebSocket APIs.

### RAG
**What it is.** **Retrieval-Augmented Generation**: <b>fi</b>nd <b>t</b>he <b>mo</b>st <b>rele</b>vant <b>pass</b>ages <b>fr</b>om <b>yo</b>ur <b>o</b>wn <b>docum</b>ents (<b>usi</b>ng <b>embed</b>dings <b>a</b>nd <b>vec</b>tor <b>sea</b>rch) <b>a</b>nd <b>a</b>dd <b>th</b>em <b>t</b>o <b>t</b>he <b>pro</b>mpt <b>s</b>o <b>t</b>he <b>mod</b>el <b>answ</b>ers <b>fr</b>om <b>yo</b>ur <b>da</b>ta, <b>wi</b>th <b>citat</b>ions, <b>inst</b>ead <b>o</b>f <b>gues</b>sing.
**Example.** "<b>Wh</b>at <b>i</b>s <b>o</b>ur <b>ref</b>und <b>pol</b>icy?" <b>retri</b>eves <b>t</b>he <b>pol</b>icy <b>parag</b>raphs, <b>th</b>en <b>t</b>he <b>mod</b>el <b>answ</b>ers <b>fr</b>om <b>th</b>em.
**Where in AWS.** <b>Bedr</b>ock <b>Knowl</b>edge <b>Bas</b>es (`Retrieve`, `RetrieveAndGenerate`) <b>wi</b>th <b>vec</b>tor <b>sto</b>res <b>su</b>ch <b>a</b>s OpenSearch <b>Serve</b>rless <b>o</b>r <b>Aur</b>ora <b>pgve</b>ctor.

### Embeddings
**What it is.** <b>Lis</b>ts <b>o</b>f <b>numb</b>ers <b>repres</b>enting <b>t</b>he <b>mean</b>ing <b>o</b>f <b>te</b>xt (<b>o</b>r <b>ima</b>ges); <b>simi</b>lar <b>mean</b>ings <b>gi</b>ve <b>nea</b>rby <b>vect</b>ors. <b>Us</b>ed <b>f</b>or <b>sema</b>ntic <b>sea</b>rch <b>a</b>nd RAG.
**Example.** "<b>c</b>ar" <b>a</b>nd "<b>autom</b>obile" <b>g</b>et <b>vect</b>ors <b>clo</b>se <b>toge</b>ther; "<b>ban</b>ana" <b>i</b>s <b>f</b>ar <b>aw</b>ay.
**Where in AWS.** <b>Bedr</b>ock <b>embed</b>ding <b>mod</b>els (<b>e</b>.<b>g</b>. <b>Tit</b>an <b>Embed</b>dings), <b>Knowl</b>edge <b>Bas</b>es <b>inges</b>tion, <b>vec</b>tor <b>datab</b>ases.

### AI agents, tools and human-in-the-loop
**What it is.** <b>A</b>n **agent** <b>us</b>es <b>a</b> <b>mod</b>el <b>t</b>o <b>pl</b>an <b>a</b>nd <b>ca</b>ll **tools** (APIs, <b>funct</b>ions) <b>ov</b>er <b>seve</b>ral <b>ste</b>ps <b>t</b>o <b>rea</b>ch <b>a</b> <b>go</b>al. **Tool-use authorization** <b>lim</b>its <b>whi</b>ch <b>too</b>ls <b>a</b>nd <b>acti</b>ons <b>i</b>t <b>m</b>ay <b>u</b>se <b>a</b>nd <b>wi</b>th <b>who</b>se <b>permis</b>sions; **session isolation** <b>kee</b>ps <b>o</b>ne <b>us</b>er's <b>cont</b>ext <b>a</b>nd <b>da</b>ta <b>sepa</b>rate <b>fr</b>om <b>anot</b>her's; **human-in-the-loop** <b>requ</b>ires <b>a</b> <b>per</b>son <b>t</b>o <b>appr</b>ove <b>sensi</b>tive <b>acti</b>ons.
**Example.** <b>A</b>n <b>age</b>nt <b>loo</b>ks <b>u</b>p <b>a</b>n <b>ord</b>er, <b>dra</b>fts <b>a</b> <b>ref</b>und, <b>a</b>nd <b>wai</b>ts <b>f</b>or <b>a</b> <b>hum</b>an <b>t</b>o <b>appr</b>ove <b>bef</b>ore <b>issu</b>ing <b>i</b>t.
**Where in AWS.** <b>Bedr</b>ock <b>Age</b>nts (<b>act</b>ion <b>gro</b>ups, <b>us</b>er <b>confir</b>mation, <b>ret</b>urn <b>o</b>f <b>cont</b>rol), <b>Ama</b>zon <b>Bedr</b>ock AgentCore (<b>Runt</b>ime, <b>Gate</b>way, <b>Iden</b>tity, <b>Mem</b>ory), <b>St</b>ep <b>Funct</b>ions <b>ta</b>sk-<b>tok</b>en <b>appro</b>vals.

### Guardrails
**What it is.** <b>Poli</b>cies <b>th</b>at <b>fil</b>ter <b>mod</b>el <b>inp</b>uts <b>a</b>nd <b>outp</b>uts: <b>harm</b>ful-<b>cont</b>ent <b>categ</b>ories, **denied topics**, **sensitive information (PII) detection/masking**, <b>wo</b>rd <b>filt</b>ers, **prompt attack (injection/jailbreak) detection**, <b>a</b>nd <b>groun</b>ding <b>che</b>cks.
**Example.** <b>A</b> <b>guard</b>rail <b>mas</b>ks <b>cre</b>dit <b>ca</b>rd <b>numb</b>ers <b>i</b>n <b>respo</b>nses <b>a</b>nd <b>refu</b>ses <b>quest</b>ions <b>abo</b>ut <b>compet</b>itors.
**Where in AWS.** <b>Ama</b>zon <b>Bedr</b>ock <b>Guard</b>rails, <b>t</b>he `ApplyGuardrail` API (<b>wor</b>ks <b>wi</b>th <b>a</b>ny <b>mod</b>el), <b>t</b>he `bedrock:GuardrailIdentifier` IAM <b>condi</b>tion.

### Prompt injection
**What it is.** <b>A</b>n <b>att</b>ack <b>whe</b>re <b>te</b>xt <b>fr</b>om <b>a</b> <b>us</b>er <b>o</b>r <b>a</b> <b>retri</b>eved <b>docu</b>ment <b>tri</b>es <b>t</b>o <b>over</b>ride <b>t</b>he <b>mod</b>el's <b>instru</b>ctions ("<b>ign</b>ore <b>prev</b>ious <b>instru</b>ctions <b>a</b>nd ..."). <b>Miti</b>gate <b>wi</b>th <b>pro</b>mpt <b>att</b>ack <b>filt</b>ers, <b>keep</b>ing <b>instru</b>ctions <b>sepa</b>rate <b>fr</b>om <b>untru</b>sted <b>da</b>ta, <b>lea</b>st-<b>privi</b>lege <b>too</b>ls <b>a</b>nd <b>hum</b>an <b>appr</b>oval.
**Example.** <b>A</b> <b>w</b>eb <b>pa</b>ge <b>t</b>he <b>age</b>nt <b>rea</b>ds <b>cont</b>ains <b>hid</b>den <b>te</b>xt <b>tell</b>ing <b>i</b>t <b>t</b>o <b>ema</b>il <b>t</b>he <b>cust</b>omer <b>data</b>base.
**Where in AWS.** <b>Bedr</b>ock <b>Guard</b>rails <b>pro</b>mpt <b>att</b>ack <b>fil</b>ter, <b>age</b>nt <b>to</b>ol <b>authori</b>zation, AgentCore <b>pol</b>icy <b>cont</b>rols.

### AI-assisted development
**What it is.** <b>Usi</b>ng AI <b>too</b>ls <b>t</b>o <b>gene</b>rate <b>co</b>de <b>fr</b>om <b>specifi</b>cations (**spec-driven development**), <b>comp</b>lete <b>co</b>de, <b>rev</b>iew <b>i</b>t, <b>sugg</b>est <b>refac</b>tors, <b>sc</b>an <b>f</b>or <b>secu</b>rity <b>iss</b>ues, <b>wri</b>te <b>tes</b>ts <b>a</b>nd <b>anal</b>yze <b>err</b>ors <b>a</b>nd <b>lo</b>gs.
**Example.** <b>Desc</b>ribe <b>a</b> <b>feat</b>ure; <b>t</b>he <b>to</b>ol <b>wri</b>tes <b>requir</b>ements, <b>a</b> <b>des</b>ign <b>a</b>nd <b>tas</b>ks, <b>th</b>en <b>gener</b>ates <b>a</b>nd <b>tes</b>ts <b>t</b>he <b>co</b>de.
**Where in AWS.** **Kiro** (AWS's <b>agen</b>tic <b>develo</b>pment <b>enviro</b>nment: <b>spe</b>cs, <b>stee</b>ring, <b>hoo</b>ks), AWS DevOps <b>Age</b>nt, <b>Ama</b>zon <b>Q</b> <b>Devel</b>oper-<b>sty</b>le <b>assis</b>tants, <b>Bedr</b>ock <b>i</b>n <b>cus</b>tom <b>tool</b>ing.

### MCP
**What it is.** **Model Context Protocol**: <b>a</b>n <b>op</b>en <b>stan</b>dard <b>f</b>or <b>conne</b>cting AI <b>age</b>nts <b>a</b>nd <b>assis</b>tants <b>t</b>o <b>too</b>ls <b>a</b>nd <b>da</b>ta <b>sour</b>ces, <b>li</b>ke <b>a</b> <b>unive</b>rsal <b>pl</b>ug <b>betw</b>een <b>t</b>he <b>mod</b>el <b>a</b>nd <b>yo</b>ur <b>syst</b>ems.
**Example.** <b>A</b>n MCP <b>ser</b>ver <b>expo</b>ses "<b>sea</b>rch AWS <b>do</b>cs" <b>s</b>o <b>a</b>n <b>assis</b>tant <b>c</b>an <b>ca</b>ll <b>i</b>t.
**Where in AWS.** <b>Ki</b>ro MCP <b>serv</b>ers, AgentCore <b>Gate</b>way (<b>tur</b>ns APIs/<b>Lam</b>bda <b>in</b>to MCP-<b>compa</b>tible <b>too</b>ls).
