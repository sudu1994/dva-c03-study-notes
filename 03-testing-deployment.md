# Domain 3: Testing and Deployment (22%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined <b>a</b>nd <b>assu</b>mes <b>n</b>o <b>earl</b>ier AWS <b>knowl</b>edge. <b>Eve</b>ry <b>to</b>ol <b>a</b>nd <b>techn</b>ique (<b>packa</b>ging, <b>conta</b>iners, <b>infrast</b>ructure <b>a</b>s <b>co</b>de, <b>pipel</b>ines, <b>deplo</b>yment <b>strat</b>egies) <b>i</b>s <b>expla</b>ined <b>fr</b>om <b>ze</b>ro <b>bef</b>ore <b>t</b>he <b>ex</b>am <b>deta</b>ils. <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>al</b>so <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 11 of the 50 scored questions.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>pack</b>age <b>applic</b>ations (<b>co</b>de, <b>depend</b>encies, <b>conta</b>iners, <b>configu</b>ration), <b>te</b>st <b>th</b>em <b>i</b>n <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices (AWS) <b>enviro</b>nments (SAM/CDK/CloudFormation, <b>moc</b>ks, <b>te</b>st <b>eve</b>nts, <b>enviro</b>nments, AI-<b>gener</b>ated <b>tes</b>ts), <b>a</b>nd <b>sh</b>ip <b>th</b>em <b>wi</b>th AWS <b>Conti</b>nuous <b>Integr</b>ation / <b>Conti</b>nuous <b>Deli</b>very (CI/CD) <b>serv</b>ices <b>a</b>nd <b>sa</b>fe <b>deplo</b>yment <b>strat</b>egies <b>wi</b>th <b>roll</b>back.
>
> <b>Ta</b>gs <b>li</b>ke `[also: DOP]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t <b>i</b>s <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>tas</b>ks <b>a</b>nd <b>ski</b>lls](#exam-tasks-and-skills)
- [<b>Ta</b>sk 3.1: <b>Prep</b>are <b>applic</b>ation <b>artif</b>acts](#task-31-prepare-application-artifacts)
- [<b>Ta</b>sk 3.2: <b>Imple</b>ment <b>a</b>nd <b>auto</b>mate <b>test</b>ing](#task-32-implement-and-automate-testing)
- [<b>Ta</b>sk 3.3: <b>Dep</b>loy <b>co</b>de <b>wi</b>th AWS CI/CD <b>serv</b>ices](#task-33-deploy-code-with-aws-cicd-services)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam tasks and skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial DVA-C03 <b>ex</b>am <b>gui</b>de. <b>Exa</b>ct <b>word</b>ing: https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html

### Task 3.1: Prepare application artifacts to be deployed to AWS
- **3.1.1** <b>Man</b>age <b>depend</b>encies <b>f</b>or <b>co</b>de <b>modu</b>les (<b>enviro</b>nment <b>varia</b>bles, <b>configu</b>ration <b>fil</b>es, <b>conta</b>iner <b>ima</b>ges) <b>wit</b>hin <b>pack</b>ages.
- **3.1.2** <b>Bui</b>ld <b>a</b>nd <b>man</b>age <b>conta</b>iner <b>ima</b>ges (<b>Elas</b>tic <b>Conta</b>iner <b>Regi</b>stry [ECR], <b>Docker</b>files, <b>ima</b>ge <b>tagg</b>ing, <b>lifec</b>ycle <b>poli</b>cies).
- **3.1.3** <b>U</b>se <b>co</b>de <b>reposi</b>tories <b>i</b>n <b>deplo</b>yment <b>enviro</b>nments.
- **3.1.4** <b>Man</b>age <b>enviro</b>nment-<b>spec</b>ific <b>configu</b>ration (AppConfig, <b>Param</b>eter <b>Sto</b>re, <b>Secr</b>ets <b>Mana</b>ger, <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>face [API] <b>Gate</b>way, <b>Lam</b>bda).
- **3.1.5** <b>U</b>se API <b>Gate</b>way <b>feat</b>ures (<b>sta</b>ge-<b>spec</b>ific URLs, <b>endpo</b>ints).

### Task 3.2: Implement and automate application testing
- **3.2.1** <b>Deve</b>lop <b>a</b>nd <b>vali</b>date <b>tes</b>ts (<b>Serve</b>rless <b>Applic</b>ation <b>Mod</b>el [SAM], <b>Clo</b>ud <b>Develo</b>pment <b>K</b>it [CDK], CloudFormation).
- **3.2.2** <b>U</b>se <b>mo</b>ck <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>faces (APIs) <b>f</b>or <b>exte</b>rnal <b>depend</b>encies (API <b>Gate</b>way).
- **3.2.3** <b>Cre</b>ate <b>applic</b>ation <b>te</b>st <b>eve</b>nts (JavaScript <b>Obj</b>ect <b>Nota</b>tion [JSON] <b>payl</b>oads <b>f</b>or <b>Lam</b>bda <b>a</b>nd API <b>Gate</b>way).
- **3.2.4** <b>Cre</b>ate <b>a</b>nd <b>confi</b>gure <b>applic</b>ation <b>enviro</b>nments (<b>Lam</b>bda <b>alia</b>ses, <b>conta</b>iner <b>ima</b>ge <b>ta</b>gs, <b>Ampl</b>ify <b>bran</b>ches, AWS <b>Copi</b>lot <b>enviro</b>nments, API <b>Gate</b>way APIs).
- **3.2.5** <b>U</b>se AWS <b>Artif</b>icial <b>Intell</b>igence (AI) <b>too</b>ls <b>t</b>o <b>gene</b>rate <b>tes</b>ts <b>a</b>nd <b>auto</b>mate <b>test</b>ing (<b>execu</b>tion, <b>res</b>ult <b>anal</b>ysis, <b>regre</b>ssion, <b>cove</b>rage).

### Task 3.3: Deploy code with AWS CI/CD services
- **3.3.1** <b>U</b>se <b>Lam</b>bda <b>packa</b>ging <b>meth</b>ods (.<b>z</b>ip, <b>conta</b>iner <b>ima</b>ges, <b>lay</b>ers).
- **3.3.2** <b>Dep</b>loy <b>contain</b>erized <b>ap</b>ps (<b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice [ECS] <b>ta</b>sk <b>defini</b>tions, <b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice [EKS] <b>manif</b>ests, <b>Farg</b>ate, <b>roll</b>ing <b>upda</b>tes).
- **3.3.3** <b>U</b>se <b>Infrast</b>ructure <b>a</b>s <b>Co</b>de (IaC) <b>templ</b>ates (CloudFormation, SAM).
- **3.3.4** <b>Dep</b>loy <b>revis</b>ions <b>wi</b>th CodeDeploy.
- **3.3.5** <b>Orches</b>trate CI/CD <b>wi</b>th CodePipeline (<b>lin</b>ked <b>reposi</b>tories, <b>mul</b>ti-<b>enviro</b>nment <b>progre</b>ssion).
- **3.3.6** <b>Imple</b>ment <b>deplo</b>yment <b>strat</b>egies (<b>bl</b>ue/<b>gre</b>en, <b>can</b>ary, <b>roll</b>ing).
- **3.3.7** <b>Imple</b>ment <b>autom</b>atic <b>o</b>r <b>man</b>ual <b>roll</b>back (CloudFormation, CodeDeploy).
- **3.3.8** <b>U</b>se <b>sou</b>rce <b>cont</b>rol <b>feat</b>ures <b>f</b>or <b>vers</b>ions <b>a</b>nd <b>rele</b>ases (<b>lab</b>els, <b>bran</b>ches).
- **3.3.9** <b>U</b>se AWS AI <b>too</b>ls <b>i</b>n CI/CD (<b>deplo</b>yment <b>appro</b>vals, <b>enviro</b>nment <b>provis</b>ioning, <b>po</b>st-<b>deplo</b>yment <b>valid</b>ation).

---

## Task 3.1: Prepare application artifacts

**The big picture.** <b>A</b>n **artifact** <b>i</b>s <b>t</b>he <b>fini</b>shed, <b>deplo</b>yable <b>thi</b>ng <b>yo</b>ur <b>bui</b>ld <b>prod</b>uces: <b>a</b> <b>z</b>ip <b>fi</b>le, <b>a</b> <b>conta</b>iner <b>ima</b>ge, <b>a</b> <b>temp</b>late. <b>T</b>he <b>heal</b>thy <b>work</b>flow <b>i</b>s **build once, deploy many**: <b>bui</b>ld <b>o</b>ne <b>arti</b>fact, <b>th</b>en <b>prom</b>ote <b>th</b>at *<b>sa</b>me* <b>arti</b>fact <b>thro</b>ugh <b>d</b>ev → <b>te</b>st → <b>produ</b>ction, <b>chan</b>ging <b>on</b>ly <b>t</b>he **configuration** (<b>data</b>base <b>addr</b>ess, <b>feat</b>ure <b>swit</b>ches) <b>fr</b>om <b>outs</b>ide. <b>I</b>f <b>y</b>ou <b>rebu</b>ild <b>p</b>er <b>enviro</b>nment, <b>wh</b>at <b>y</b>ou <b>tes</b>ted <b>i</b>s <b>n</b>ot <b>wh</b>at <b>y</b>ou <b>sh</b>ip.

### Managing dependencies and packages (skill 3.1.1) `[also: DOP]`

**What a dependency is.** <b>Yo</b>ur <b>co</b>de <b>us</b>es <b>libra</b>ries <b>writ</b>ten <b>b</b>y <b>oth</b>ers (<b>a</b> <b>data</b>base <b>dri</b>ver, <b>a</b> JSON <b>par</b>ser). <b>Tho</b>se <b>a</b>re <b>i</b>ts **dependencies**. <b>Th</b>ey <b>mu</b>st <b>tra</b>vel <b>wi</b>th <b>t</b>he <b>co</b>de, <b>i</b>n <b>t</b>he <b>rig</b>ht <b>vers</b>ion, <b>t</b>o <b>t</b>he <b>pla</b>ce <b>i</b>t <b>ru</b>ns. <b>Mo</b>st "<b>wor</b>ks <b>o</b>n <b>m</b>y <b>mach</b>ine, <b>fai</b>ls <b>i</b>n <b>Lam</b>bda" <b>bu</b>gs <b>a</b>re <b>depen</b>dency <b>o</b>r <b>packa</b>ging <b>bu</b>gs.

**Per language.**
- **Python**: `requirements.txt` / `pyproject.toml`; <b>inst</b>all <b>in</b>to <b>t</b>he <b>pack</b>age <b>direc</b>tory <b>o</b>r <b>a</b> <b>lay</b>er. <b>Libra</b>ries <b>wi</b>th **native (compiled) code** <b>mu</b>st <b>b</b>e <b>bui</b>lt <b>f</b>or <b>t</b>he **Lambda OS and CPU architecture**, <b>s</b>o <b>bui</b>ld <b>wi</b>th `sam build --use-container` <b>o</b>r <b>o</b>n <b>Ama</b>zon <b>Lin</b>ux/arm64.
- **Node.js**: `package.json` + <b>a</b> <b>lo</b>ck <b>fi</b>le (<b>exa</b>ct <b>vers</b>ions), <b>inst</b>all <b>wi</b>th `npm ci`, **bundle/tree-shake** (<b>rem</b>ove <b>unu</b>sed <b>co</b>de) <b>wi</b>th <b>esbu</b>ild.
- **Java**: <b>Mav</b>en/<b>Gra</b>dle <b>produ</b>cing <b>a</b> **fat JAR** (<b>every</b>thing <b>i</b>n <b>o</b>ne <b>fi</b>le). **.NET**. **Go**: <b>a</b> <b>sta</b>tic <b>bin</b>ary.

**On Lambda** <b>depend</b>encies <b>g</b>o <b>ins</b>ide <b>t</b>he <b>z</b>ip, <b>i</b>n **layers** (<b>sha</b>red <b>libra</b>ries <b>und</b>er `/opt/python`, `/opt/nodejs/node_modules`, `/opt/java/lib`), <b>o</b>r <b>i</b>n <b>a</b> **container image**. <b>Ke</b>ep <b>pack</b>ages <b>sma</b>ll: <b>smal</b>ler <b>mea</b>ns <b>fas</b>ter <b>co</b>ld <b>sta</b>rts.

**Configuration** <b>sho</b>uld <b>b</b>e <b>ke</b>pt <b>o</b>ut <b>o</b>f <b>t</b>he <b>arti</b>fact: **environment variables** (<b>n</b>on-<b>sec</b>ret <b>sett</b>ings <b>p</b>er <b>enviro</b>nment), <b>bak</b>ed-<b>i</b>n <b>con</b>fig <b>fil</b>es <b>on</b>ly <b>f</b>or <b>enviro</b>nment-<b>neut</b>ral <b>val</b>ues (<b>enviro</b>nment-<b>spec</b>ific <b>val</b>ues <b>ins</b>ide <b>t</b>he <b>arti</b>fact <b>bre</b>ak "<b>bui</b>ld <b>on</b>ce, <b>dep</b>loy <b>ma</b>ny"), <b>a</b>nd **externalized config** (AppConfig, <b>Param</b>eter <b>Sto</b>re, <b>Secr</b>ets <b>Mana</b>ger).

**Private packages: AWS CodeArtifact.** <b>A</b> <b>mana</b>ged **package repository** (<b>li</b>ke <b>a</b> <b>priv</b>ate <b>n</b>pm/PyPI) <b>f</b>or <b>n</b>pm, PyPI, <b>Mav</b>en, <b>Gra</b>dle, NuGet, <b>Car</b>go, <b>Swi</b>ft <b>a</b>nd <b>gene</b>ric <b>pack</b>ages.
- <b>Struc</b>ture: **domains** <b>cont</b>ain **repositories**. <b>A</b> <b>repos</b>itory <b>c</b>an <b>ha</b>ve **upstream repositories** <b>a</b>nd **external connections** <b>t</b>o <b>pub</b>lic <b>regis</b>tries (<b>npm</b>js, PyPI...), <b>s</b>o <b>i</b>t <b>ac</b>ts <b>a</b>s <b>a</b> **proxy and cache** <b>f</b>or <b>pub</b>lic <b>pack</b>ages <b>a</b>s <b>we</b>ll <b>a</b>s <b>ho</b>st <b>yo</b>ur <b>inte</b>rnal <b>on</b>es.
- <b>Pack</b>age <b>vers</b>ion **status**: <b>publi</b>shed / <b>unli</b>sted / <b>arch</b>ived / <b>disp</b>osed. <b>Acc</b>ess <b>v</b>ia <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement (IAM) + <b>reso</b>urce <b>poli</b>cies; <b>cro</b>ss-<b>acco</b>unt <b>shar</b>ing <b>suppo</b>rted.
- <b>Authen</b>ticate <b>wi</b>th `aws codeartifact login --tool npm|pip|twine` (<b>tok</b>en <b>val</b>id <b>u</b>p <b>t</b>o 12 <b>h</b>); <b>u</b>se <b>i</b>t <b>fr</b>om CodeBuild.

**Exam traps**
- "<b>Sha</b>re <b>inte</b>rnal <b>libra</b>ries <b>acr</b>oss <b>tea</b>ms <b>a</b>nd <b>cac</b>he <b>pub</b>lic <b>pack</b>ages" → **CodeArtifact** <b>wi</b>th <b>a</b>n <b>upst</b>ream/<b>exte</b>rnal <b>conne</b>ction.
- "<b>Lam</b>bda <b>fai</b>ls <b>impor</b>ting <b>a</b> <b>comp</b>iled <b>libr</b>ary" → <b>bui</b>ld <b>f</b>or <b>t</b>he **Lambda OS/architecture** (<b>conta</b>iner <b>bui</b>ld).
- "<b>Sa</b>me <b>arti</b>fact <b>prom</b>oted <b>acr</b>oss <b>enviro</b>nments" → <b>extern</b>alize <b>con</b>fig.

### Building and managing container images (skill 3.1.2) `[also: DOP, SAA]`

**What a container is.** <b>A</b> **container** <b>pack</b>ages <b>yo</b>ur <b>a</b>pp <b>pl</b>us <b>every</b>thing <b>i</b>t <b>nee</b>ds (<b>runt</b>ime, <b>libra</b>ries, OS <b>fil</b>es) <b>in</b>to <b>o</b>ne <b>port</b>able <b>un</b>it <b>th</b>at <b>ru</b>ns <b>t</b>he <b>sa</b>me <b>every</b>where, <b>li</b>ke <b>a</b> <b>sea</b>led <b>lunc</b>hbox. <b>A</b>n **image** <b>i</b>s <b>t</b>he <b>re</b>ad-<b>on</b>ly <b>temp</b>late <b>a</b> <b>conta</b>iner <b>sta</b>rts <b>fr</b>om. <b>A</b> **Dockerfile** <b>i</b>s <b>t</b>he <b>rec</b>ipe <b>th</b>at <b>bui</b>lds <b>a</b>n <b>ima</b>ge. <b>A</b> **registry** <b>sto</b>res <b>ima</b>ges; AWS's <b>i</b>s **Amazon Elastic Container Registry (ECR)**.

**Dockerfile basics.** `FROM` (<b>ba</b>se <b>ima</b>ge; <b>f</b>or <b>Lam</b>bda <b>e</b>.<b>g</b>. `public.ecr.aws/lambda/python:3.13`), `WORKDIR`, `COPY`, `RUN` (<b>inst</b>all <b>thi</b>ngs), `ENV`, `EXPOSE`, `USER` (<b>r</b>un <b>a</b>s **non-root**), `ENTRYPOINT`/`CMD` (<b>wh</b>at <b>sta</b>rts). **Multi-stage builds** <b>comp</b>ile <b>i</b>n <b>o</b>ne <b>sta</b>ge <b>a</b>nd <b>co</b>py <b>on</b>ly <b>t</b>he <b>resu</b>lts <b>in</b>to <b>a</b> <b>sl</b>im <b>fin</b>al <b>sta</b>ge (<b>smal</b>ler, <b>saf</b>er <b>ima</b>ges). `.dockerignore` <b>excl</b>udes <b>fil</b>es. **Layer caching**: <b>ea</b>ch <b>instru</b>ction <b>i</b>s <b>a</b> <b>cac</b>hed <b>lay</b>er, <b>s</b>o <b>co</b>py <b>depen</b>dency <b>manif</b>ests *<b>bef</b>ore* <b>sou</b>rce <b>co</b>de <b>s</b>o <b>uncha</b>nged <b>depend</b>encies <b>a</b>re <b>n</b>ot <b>reinst</b>alled. `--platform linux/arm64` <b>bui</b>lds <b>f</b>or <b>Grav</b>iton.

**Publishing to ECR.** <b>Cre</b>ate <b>a</b> <b>repos</b>itory → <b>authen</b>ticate: `aws ecr get-login-password | docker login --username AWS --password-stdin <account>.dkr.ecr.<region>.amazonaws.com` → `docker tag` → `docker push`.

**Tagging.** <b>A</b> **tag** <b>i</b>s <b>a</b> <b>lab</b>el <b>o</b>n <b>a</b>n <b>ima</b>ge <b>vers</b>ion. <b>U</b>se **semantic version** <b>ta</b>gs (`1.4.2`), **Git commit SHA** <b>ta</b>gs (<b>trace</b>able <b>t</b>o <b>exa</b>ct <b>sou</b>rce) <b>a</b>nd <b>enviro</b>nment <b>ta</b>gs (`prod`); <b>pre</b>fer **immutable** <b>ta</b>gs. <b>T</b>he **tag immutability** <b>sett</b>ing <b>sto</b>ps <b>a</b> <b>t</b>ag <b>bei</b>ng <b>overwr</b>itten. <b>Dep</b>loy <b>b</b>y **digest** (`@sha256:...`, <b>t</b>he <b>exa</b>ct <b>cont</b>ent <b>ha</b>sh) <b>wh</b>en <b>y</b>ou <b>ne</b>ed <b>preci</b>sion, <b>a</b>nd <b>avo</b>id <b>depen</b>ding <b>o</b>n `latest` (<b>i</b>t <b>mov</b>es).

**Lifecycle policies.** <b>Rul</b>es <b>th</b>at <b>cle</b>an <b>u</b>p <b>o</b>ld <b>ima</b>ges <b>b</b>y <b>t</b>ag <b>sta</b>tus/<b>pre</b>fix <b>a</b>nd <b>a</b>ge/<b>cou</b>nt (<b>e</b>.<b>g</b>. <b>exp</b>ire <b>unta</b>gged <b>ima</b>ges <b>aft</b>er 14 <b>da</b>ys, <b>ke</b>ep <b>t</b>he <b>la</b>st 30 `release-*` <b>ima</b>ges). <b>Te</b>st <b>th</b>em <b>wi</b>th <b>t</b>he <b>prev</b>iew <b>fir</b>st.

**Scanning.** **Basic** <b>scan</b>ning <b>o</b>n <b>pu</b>sh, <b>o</b>r **enhanced** <b>scan</b>ning (<b>Ama</b>zon <b>Inspe</b>ctor: <b>conti</b>nuous, <b>cov</b>ers <b>Opera</b>ting <b>Sys</b>tem [OS] <b>a</b>nd <b>lang</b>uage <b>pack</b>ages).

**Also in ECR**: **replication** (<b>cro</b>ss-<b>Reg</b>ion/<b>acco</b>unt), **pull-through cache**, <b>repos</b>itory <b>poli</b>cies (<b>cro</b>ss-<b>acco</b>unt <b>pu</b>ll), <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice (KMS) <b>encry</b>ption, **image signing** (AWS <b>Sig</b>ner + <b>Nota</b>tion) <b>a</b>nd <b>verifi</b>cation.

**Build services.** **CodeBuild** (<b>Doc</b>ker <b>bui</b>lds <b>ne</b>ed **privileged mode**; <b>i</b>t <b>pus</b>hes <b>t</b>o ECR <b>usi</b>ng <b>t</b>he <b>bui</b>ld <b>ro</b>le), <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud (EC2) <b>Ima</b>ge <b>Buil</b>der <b>conta</b>iner <b>reci</b>pes, <b>loc</b>al <b>Doc</b>ker/<b>Fin</b>ch.

**Exam traps**
- "<b>Prev</b>ent <b>overwr</b>iting <b>a</b> <b>rele</b>ased <b>ima</b>ge <b>t</b>ag" → **tag immutability**.
- "<b>Stor</b>age <b>co</b>st <b>fr</b>om <b>ma</b>ny <b>o</b>ld <b>ima</b>ges" → **lifecycle policy**.
- "<b>Tra</b>ce <b>a</b> <b>runn</b>ing <b>conta</b>iner <b>ba</b>ck <b>t</b>o <b>sou</b>rce" → **commit SHA tag**.
- "CodeBuild <b>c</b>an't <b>r</b>un <b>doc</b>ker <b>bui</b>ld" → <b>ena</b>ble **privileged mode**.

### Using code repositories (skill 3.1.3) `[also: DOP]`

**What it is.** <b>A</b> **code repository** <b>sto</b>res <b>yo</b>ur <b>sou</b>rce <b>wi</b>th <b>fu</b>ll <b>hist</b>ory (<b>alm</b>ost <b>alw</b>ays **Git**). <b>I</b>t <b>i</b>s <b>t</b>he <b>star</b>ting <b>poi</b>nt <b>o</b>f <b>eve</b>ry <b>pipe</b>line: <b>a</b> <b>cha</b>nge <b>pus</b>hed <b>t</b>o <b>t</b>he <b>re</b>po <b>i</b>s <b>wh</b>at <b>kic</b>ks <b>o</b>ff <b>bui</b>ld <b>a</b>nd <b>dep</b>loy.

- **Hosting**: GitHub, GitLab, <b>Bitbu</b>cket (<b>conne</b>cted <b>t</b>o AWS <b>thro</b>ugh **AWS CodeConnections**, <b>form</b>erly CodeStar <b>Connec</b>tions, <b>a</b>n <b>Op</b>en <b>Authori</b>zation [OAuth]/GitHub <b>A</b>pp <b>conne</b>ction <b>us</b>ed <b>b</b>y CodePipeline, CodeBuild <b>a</b>nd <b>oth</b>ers), <b>o</b>r AWS CodeCommit (<b>avail</b>able <b>t</b>o <b>exis</b>ting <b>custo</b>mers).
- **Triggers**: CodePipeline <b>sou</b>rce <b>acti</b>ons <b>sta</b>rt <b>o</b>n <b>pus</b>hes <b>t</b>o <b>a</b> <b>bra</b>nch, <b>o</b>n **tags**, <b>o</b>r <b>o</b>n **pull requests** (<b>wi</b>th <b>filt</b>ers <b>o</b>n <b>bran</b>ches/<b>fi</b>le <b>pat</b>hs <b>v</b>ia <b>pipe</b>line **triggers**); CodeBuild **webhooks** <b>bui</b>ld <b>pu</b>ll <b>requ</b>ests (PRs); CloudFormation **Git sync** <b>depl</b>oys <b>sta</b>cks <b>stra</b>ight <b>fr</b>om <b>a</b> <b>re</b>po.
- **Branching**: <b>feat</b>ure <b>bran</b>ches + <b>pu</b>ll <b>requ</b>ests <b>wi</b>th CI <b>che</b>cks; <b>ma</b>in/<b>tru</b>nk <b>depl</b>oys; <b>rele</b>ase <b>bran</b>ches; **tags** <b>ma</b>rk <b>rele</b>ases (`v1.2.0`).
- **Hygiene**: <b>n</b>o <b>secr</b>ets <b>i</b>n <b>t</b>he <b>re</b>po (<b>u</b>se <b>Secr</b>ets <b>Mana</b>ger; <b>sec</b>ret <b>scan</b>ners), <b>a</b> `.gitignore`, <b>a</b>nd <b>build</b>spec/<b>apps</b>pec/<b>templ</b>ates <b>versi</b>oned <b>wi</b>th <b>t</b>he <b>co</b>de (**everything as code**).

**Exam traps**
- "<b>Sta</b>rt <b>t</b>he <b>pipe</b>line <b>wh</b>en <b>co</b>de <b>i</b>s <b>pus</b>hed <b>t</b>o `main` <b>i</b>n GitHub" → **CodePipeline source action via CodeConnections**.
- "<b>R</b>un <b>tes</b>ts <b>o</b>n <b>eve</b>ry <b>pu</b>ll <b>requ</b>est" → **CodeBuild PR webhook / pipeline PR trigger**.

### Environment-specific configuration (skill 3.1.4) `[also: DOP]`

**The problem.** <b>T</b>he <b>sa</b>me <b>co</b>de <b>nee</b>ds <b>diffe</b>rent <b>sett</b>ings <b>i</b>n <b>d</b>ev <b>a</b>nd <b>pr</b>od (<b>data</b>base URL, <b>tab</b>le <b>nam</b>es, <b>feat</b>ure <b>swit</b>ches). <b>Putt</b>ing <b>th</b>em <b>i</b>n <b>co</b>de <b>for</b>ces <b>a</b> <b>rebu</b>ild <b>p</b>er <b>enviro</b>nment, <b>a</b>nd <b>putt</b>ing <b>secr</b>ets <b>i</b>n <b>co</b>de <b>lea</b>ks <b>th</b>em. <b>S</b>o <b>sett</b>ings <b>li</b>ve **outside** <b>t</b>he <b>arti</b>fact <b>a</b>nd <b>a</b>re <b>supp</b>lied <b>a</b>t <b>dep</b>loy <b>o</b>r <b>r</b>un <b>ti</b>me. AWS <b>off</b>ers <b>seve</b>ral <b>pla</b>ces; <b>ea</b>ch <b>fi</b>ts <b>a</b> <b>diffe</b>rent <b>ne</b>ed:

- **AWS AppConfig** <b>i</b>s <b>f</b>or <b>configu</b>ration <b>y</b>ou <b>wa</b>nt <b>t</b>o <b>cha</b>nge **while the app runs**, <b>saf</b>ely: **feature flags** (<b>swi</b>tch <b>a</b> <b>feat</b>ure <b>o</b>n <b>f</b>or 10% <b>o</b>f <b>use</b>rs) <b>a</b>nd <b>tun</b>ing <b>val</b>ues. <b>I</b>t <b>valid</b>ates <b>chan</b>ges (**validators**: JSON <b>Sch</b>ema <b>o</b>r <b>a</b> <b>Lam</b>bda), <b>rol</b>ls <b>th</b>em <b>o</b>ut <b>gradu</b>ally <b>wi</b>th **deployment strategies** (<b>lin</b>ear/<b>expone</b>ntial <b>pl</b>us <b>a</b> <b>ba</b>ke <b>ti</b>me <b>t</b>o <b>wat</b>ch <b>f</b>or <b>trou</b>ble) <b>a</b>nd **automatically rolls back if a CloudWatch alarm fires**. <b>Ap</b>ps <b>re</b>ad <b>i</b>t <b>thro</b>ugh <b>t</b>he **AppConfig Agent / Lambda extension**, <b>whi</b>ch <b>cac</b>hes <b>loca</b>lly <b>a</b>nd <b>pol</b>ls. <b>Con</b>fig <b>c</b>an <b>co</b>me <b>fr</b>om <b>t</b>he AppConfig <b>hos</b>ted <b>sto</b>re, <b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice (S3), <b>Param</b>eter <b>Sto</b>re, <b>Secr</b>ets <b>Mana</b>ger <b>o</b>r CodePipeline.
- **Parameter Store** <b>i</b>s <b>a</b> <b>hierar</b>chical <b>k</b>ey-<b>val</b>ue <b>sto</b>re: `/myapp/dev/db-url` <b>a</b>nd `/myapp/prod/db-url`, <b>fetc</b>hed <b>wi</b>th `GetParametersByPath`; `SecureString` <b>f</b>or <b>sim</b>ple <b>secr</b>ets.
- **Secrets Manager** <b>i</b>s <b>f</b>or <b>creden</b>tials, <b>wi</b>th <b>rota</b>tion.
- **Lambda environment variables** <b>a</b>re <b>sta</b>tic <b>p</b>er-<b>func</b>tion <b>sett</b>ings (<b>tab</b>le <b>nam</b>es, <b>sta</b>ge). <b>Th</b>ey <b>bel</b>ong <b>t</b>o <b>a</b> <b>func</b>tion **version**, <b>s</b>o <b>y</b>ou <b>can</b>not <b>ha</b>ve <b>diffe</b>rent <b>val</b>ues <b>p</b>er <b>ali</b>as; <b>u</b>se <b>sepa</b>rate <b>funct</b>ions/<b>sta</b>cks <b>p</b>er <b>enviro</b>nment, <b>sta</b>ge <b>varia</b>bles, <b>o</b>r AppConfig.
- **API Gateway stage variables** <b>a</b>re <b>p</b>er-<b>sta</b>ge <b>val</b>ues (<b>su</b>ch <b>a</b>s `lambdaAlias=prod` <b>o</b>r <b>a</b> <b>back</b>end <b>Unif</b>orm <b>Reso</b>urce <b>Loca</b>tor [URL]) <b>refer</b>enced <b>ins</b>ide <b>integr</b>ations, <b>e</b>.<b>g</b>. `arn:...:function:name:${stageVariables.lambdaAlias}`. <b>T</b>he <b>Lam</b>bda <b>permi</b>ssion <b>mu</b>st <b>all</b>ow <b>ea</b>ch <b>ali</b>as <b>bei</b>ng <b>refer</b>enced.
- **IaC parameters/mappings** <b>sup</b>ply <b>enviro</b>nment-<b>spec</b>ific <b>infrast</b>ructure <b>val</b>ues (<b>inst</b>ance <b>siz</b>es, <b>dom</b>ain <b>nam</b>es).

| <b>Mecha</b>nism | <b>Be</b>st <b>f</b>or |
|---|---|
| **AppConfig** | <b>Dyna</b>mic <b>con</b>fig <b>a</b>nd <b>feat</b>ure <b>fla</b>gs, <b>grad</b>ual <b>roll</b>out, <b>valid</b>ation, <b>ala</b>rm <b>roll</b>back |
| **Parameter Store** | <b>Hierar</b>chical <b>p</b>er-<b>enviro</b>nment <b>con</b>fig, <b>che</b>ap <b>sim</b>ple <b>secr</b>ets |
| **Secrets Manager** | <b>Creden</b>tials <b>wi</b>th <b>rota</b>tion |
| **Lambda environment variables** | <b>Sta</b>tic <b>p</b>er-<b>func</b>tion <b>sett</b>ings |
| **API Gateway stage variables** | <b>P</b>er-<b>sta</b>ge <b>val</b>ues <b>i</b>n API <b>integr</b>ations |
| **IaC parameters/mappings** | <b>Enviro</b>nment-<b>spec</b>ific <b>infrast</b>ructure <b>val</b>ues |

**Exam traps**
- "<b>Tog</b>gle <b>a</b> <b>feat</b>ure <b>f</b>or 10% <b>o</b>f <b>use</b>rs <b>a</b>nd <b>ro</b>ll <b>ba</b>ck <b>automat</b>ically <b>i</b>f <b>err</b>ors <b>ri</b>se" → **AppConfig feature flag with a deployment strategy + alarm rollback**.
- "<b>Sa</b>me API, <b>diffe</b>rent <b>Lam</b>bda <b>ali</b>as <b>p</b>er <b>sta</b>ge" → **stage variables**.
- "<b>Vali</b>date <b>configu</b>ration <b>bef</b>ore <b>deplo</b>ying <b>i</b>t" → **AppConfig validators**.

### API Gateway stages and endpoints (skill 3.1.5) `[also: DOP]`

**Stages.** <b>I</b>n REST APIs, <b>y</b>ou <b>ed</b>it <b>t</b>he API, <b>th</b>en **deploy** <b>i</b>t: <b>a</b> **deployment** <b>i</b>s <b>a</b> <b>snap</b>shot <b>o</b>f <b>t</b>he API <b>a</b>t <b>th</b>at <b>mom</b>ent, <b>publi</b>shed <b>t</b>o <b>a</b> **stage** (`dev`, `test`, `prod`). <b>Ea</b>ch <b>sta</b>ge <b>h</b>as <b>i</b>ts <b>o</b>wn **stage-specific URL**: `https://{api-id}.execute-api.{region}.amazonaws.com/{stage}/{resource}`. **Changes are not live until you deploy** <b>t</b>o <b>t</b>he <b>sta</b>ge (REST). <b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol (HTTP) APIs <b>c</b>an **auto-deploy**, <b>a</b>nd <b>t</b>he `$default` <b>sta</b>ge <b>ser</b>ves <b>a</b>t <b>t</b>he <b>ro</b>ot <b>pa</b>th.

**Stage settings.** <b>Sta</b>ge <b>varia</b>bles, <b>throt</b>tling, <b>cach</b>ing, <b>logg</b>ing (<b>execu</b>tion/<b>acc</b>ess <b>lo</b>gs), <b>X</b>-<b>R</b>ay <b>trac</b>ing, <b>W</b>eb <b>Applic</b>ation <b>Fire</b>wall (WAF; REST), <b>cli</b>ent <b>certif</b>icates, <b>a</b>nd **canary settings** (<b>rou</b>te <b>a</b> <b>perce</b>ntage <b>o</b>f <b>sta</b>ge <b>traf</b>fic <b>t</b>o <b>a</b> <b>n</b>ew <b>deplo</b>yment, <b>wi</b>th <b>can</b>ary-<b>spec</b>ific <b>sta</b>ge <b>vari</b>able <b>overr</b>ides; <b>th</b>en <b>prom</b>ote <b>o</b>r <b>ro</b>ll <b>ba</b>ck).

**Endpoint types.**
- **Edge-optimized**: <b>requ</b>ests <b>ent</b>er <b>v</b>ia CloudFront <b>ed</b>ge <b>locat</b>ions (<b>Poi</b>nts <b>o</b>f <b>Pres</b>ence, POPs); <b>a</b> <b>cus</b>tom <b>dom</b>ain's <b>certif</b>icate <b>mu</b>st <b>b</b>e <b>i</b>n <b>u</b>s-<b>ea</b>st-1.
- **Regional**: <b>ser</b>ved <b>fr</b>om <b>t</b>he API's <b>Reg</b>ion; <b>certif</b>icate <b>i</b>n <b>th</b>at <b>Reg</b>ion; <b>p</b>ut <b>yo</b>ur <b>o</b>wn CloudFront <b>i</b>n <b>fro</b>nt <b>i</b>f <b>nee</b>ded.
- **Private**: <b>reach</b>able <b>on</b>ly <b>thro</b>ugh <b>a</b> <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud (VPC) <b>inter</b>face <b>endp</b>oint <b>f</b>or `execute-api`; <b>a</b> **resource policy is required**; <b>rea</b>ch <b>i</b>t <b>v</b>ia <b>t</b>he <b>endp</b>oint-<b>spec</b>ific <b>Dom</b>ain <b>Na</b>me <b>Sys</b>tem (DNS) <b>na</b>me <b>o</b>r <b>priv</b>ate DNS.

**Custom domain names.** `api.example.com` <b>wi</b>th <b>a</b>n AWS <b>Certif</b>icate <b>Mana</b>ger (ACM) <b>certif</b>icate <b>a</b>nd **base path mappings** (`/v1` → API <b>A</b> <b>sta</b>ge <b>pr</b>od, `/v2` → API <b>B</b>) <b>o</b>r <b>rout</b>ing <b>rul</b>es; <b>a</b> <b>Rou</b>te 53 <b>ali</b>as <b>rec</b>ord <b>poi</b>nts <b>t</b>o <b>t</b>he <b>dom</b>ain's <b>tar</b>get. <b>Y</b>ou <b>c</b>an <b>disa</b>ble <b>t</b>he <b>defa</b>ult `execute-api` <b>endp</b>oint <b>t</b>o <b>for</b>ce <b>u</b>se <b>o</b>f <b>t</b>he <b>cus</b>tom <b>dom</b>ain.

**Versioning APIs.** <b>U</b>se <b>ba</b>se <b>pat</b>hs (`/v1`, `/v2`), <b>sepa</b>rate <b>sta</b>ges, <b>o</b>r <b>sepa</b>rate APIs.

**Exam traps**
- "<b>Te</b>st <b>a</b> <b>n</b>ew API <b>vers</b>ion <b>o</b>n 10% <b>o</b>f <b>pr</b>od <b>traf</b>fic" → **stage canary**.
- "API <b>reach</b>able <b>on</b>ly <b>fr</b>om <b>o</b>ur VPC" → **private API + resource policy**.
- "<b>Chan</b>ges <b>n</b>ot <b>show</b>ing" → **deploy the API to the stage**.

---

## Task 3.2: Implement and automate testing

**Why test in the cloud context.** <b>Serve</b>rless <b>a</b>nd <b>clo</b>ud <b>ap</b>ps <b>a</b>re <b>mos</b>tly <b>gl</b>ue <b>betw</b>een <b>mana</b>ged <b>serv</b>ices, <b>s</b>o <b>the</b>re <b>a</b>re <b>thr</b>ee <b>lay</b>ers <b>o</b>f <b>test</b>ing: **unit tests** (<b>o</b>ne <b>func</b>tion, <b>wi</b>th <b>t</b>he AWS <b>cal</b>ls <b>fak</b>ed/**mocked**), **integration tests** (<b>t</b>he <b>re</b>al <b>pie</b>ces <b>talk</b>ing <b>t</b>o <b>ea</b>ch <b>oth</b>er, <b>idea</b>lly <b>agai</b>nst <b>a</b> <b>re</b>al <b>depl</b>oyed <b>d</b>ev <b>sta</b>ck), <b>a</b>nd **end-to-end tests** (<b>t</b>he <b>who</b>le <b>us</b>er <b>fl</b>ow). <b>A</b> **mock** <b>i</b>s <b>a</b> <b>sta</b>nd-<b>i</b>n <b>th</b>at <b>retu</b>rns <b>can</b>ned <b>answ</b>ers <b>s</b>o <b>y</b>ou <b>c</b>an <b>te</b>st <b>with</b>out <b>t</b>he <b>re</b>al <b>depen</b>dency.

### Developing and validating tests with SAM, CDK and CloudFormation (skill 3.2.1) `[also: DOP]`

**Infrastructure as Code (IaC)** <b>mea</b>ns <b>descr</b>ibing <b>clo</b>ud <b>resou</b>rces (<b>funct</b>ions, <b>tab</b>les, <b>que</b>ues) <b>i</b>n <b>te</b>xt <b>fil</b>es <b>th</b>at <b>a</b> <b>to</b>ol <b>depl</b>oys, <b>inst</b>ead <b>o</b>f <b>clic</b>king <b>i</b>n <b>t</b>he <b>cons</b>ole. <b>I</b>t <b>mak</b>es <b>enviro</b>nments <b>repea</b>table <b>a</b>nd <b>test</b>able. AWS <b>h</b>as <b>thr</b>ee <b>rela</b>ted <b>too</b>ls:
- **CloudFormation**: <b>t</b>he <b>ba</b>se <b>serv</b>ice; <b>y</b>ou <b>wri</b>te <b>a</b> <b>temp</b>late (JSON/YAML) <b>a</b>nd <b>i</b>t <b>crea</b>tes <b>a</b> **stack** <b>o</b>f <b>resou</b>rces.
- **AWS SAM (Serverless Application Model)**: <b>a</b> <b>short</b>hand <b>lay</b>er <b>o</b>n <b>t</b>op <b>o</b>f CloudFormation <b>f</b>or <b>serve</b>rless <b>ap</b>ps.
- **AWS CDK (Cloud Development Kit)**: <b>wri</b>te <b>infrast</b>ructure <b>i</b>n <b>a</b> <b>nor</b>mal <b>progra</b>mming <b>lang</b>uage (TypeScript, <b>Pyt</b>hon...); <b>i</b>t <b>gener</b>ates CloudFormation.

**AWS SAM.**
- <b>A</b> <b>temp</b>late <b>wi</b>th `Transform: AWS::Serverless-2016-10-31` <b>a</b>nd <b>sho</b>rt <b>reso</b>urce <b>typ</b>es: `AWS::Serverless::Function`, `Api`, `HttpApi`, `SimpleTable`, `LayerVersion`, `StateMachine`, `Application`, `Connector` (<b>gener</b>ates <b>permis</b>sions <b>betw</b>een <b>resou</b>rces). <b>A</b> **Globals** <b>sect</b>ion <b>se</b>ts <b>sha</b>red <b>defa</b>ults. **Policy templates** (`DynamoDBCrudPolicy`, `S3ReadPolicy`, `SQSPollerPolicy`) <b>gi</b>ve <b>rea</b>dy-<b>ma</b>de <b>lea</b>st-<b>privi</b>lege <b>permis</b>sions.
- **SAM Command Line Interface (CLI)**:
  - `sam init` (<b>scaf</b>fold), **`sam build`** (<b>reso</b>lve <b>depend</b>encies; `--use-container` <b>bui</b>lds <b>i</b>n <b>a</b> <b>Lam</b>bda-<b>li</b>ke <b>conta</b>iner).
  - **`sam local invoke`** <b>ru</b>ns <b>a</b> <b>func</b>tion <b>loca</b>lly <b>i</b>n <b>Doc</b>ker <b>wi</b>th <b>a</b>n <b>eve</b>nt <b>fi</b>le (`-e event.json`); **`sam local start-api`** <b>emul</b>ates API <b>Gate</b>way <b>loca</b>lly; `sam local start-lambda` <b>emul</b>ates <b>t</b>he <b>Lam</b>bda <b>endp</b>oint.
  - **`sam local generate-event`** <b>crea</b>tes <b>sam</b>ple <b>eve</b>nts (`s3 put`, `apigateway aws-proxy`, `sqs receive-message`, `dynamodb update`...).
  - **`sam deploy --guided`** <b>pack</b>ages <b>t</b>o S3/ECR <b>a</b>nd <b>depl</b>oys <b>v</b>ia <b>a</b> CloudFormation <b>cha</b>nge <b>s</b>et.
  - **`sam sync --watch`** <b>pus</b>hes <b>co</b>de <b>chan</b>ges <b>t</b>o <b>t</b>he <b>clo</b>ud <b>quic</b>kly (<b>develo</b>pment <b>on</b>ly).
  - **`sam remote invoke`** <b>cal</b>ls <b>t</b>he <b>depl</b>oyed <b>func</b>tion <b>i</b>n <b>t</b>he <b>clo</b>ud; **`sam remote test-event`** <b>mana</b>ges <b>share</b>able <b>te</b>st <b>eve</b>nts <b>sto</b>red <b>i</b>n <b>t</b>he <b>clo</b>ud.
  - `sam logs`, `sam traces`, `sam validate` (<b>temp</b>late <b>lint</b>ing <b>wi</b>th <b>c</b>fn-<b>li</b>nt), `sam pipeline init` (<b>gener</b>ates CI/CD <b>pipel</b>ines).
- **Testing approach**: **unit tests** (<b>pyt</b>est/<b>Je</b>st) <b>wi</b>th <b>moc</b>ked AWS <b>Soft</b>ware <b>Develo</b>pment <b>K</b>it (SDK) <b>clie</b>nts (`moto`, `botocore.stub.Stubber`, `aws-sdk-client-mock`); **integration tests in the cloud** <b>agai</b>nst <b>a</b> <b>depl</b>oyed <b>d</b>ev <b>sta</b>ck (<b>prefe</b>rred <b>ov</b>er <b>hea</b>vy <b>loc</b>al <b>emula</b>tion); <b>loc</b>al <b>inv</b>oke <b>f</b>or <b>qui</b>ck <b>feed</b>back.

**AWS CDK testing** <b>us</b>es <b>t</b>he **`assertions` module**:
- **Fine-grained assertions**: `Template.fromStack(stack).hasResourceProperties('AWS::Lambda::Function', {...})`, `resourceCountIs`, `Match.objectLike`: <b>che</b>ck <b>th</b>at <b>spec</b>ific <b>resou</b>rces <b>ha</b>ve <b>spec</b>ific <b>prope</b>rties.
- **Snapshot tests**: <b>comp</b>are <b>t</b>he <b>synthe</b>sized <b>temp</b>late <b>t</b>o <b>a</b> <b>sto</b>red <b>snap</b>shot <b>t</b>o <b>cat</b>ch **unintended changes**.
- <b>Valid</b>ation <b>wi</b>th **Aspects** / <b>c</b>dk-<b>n</b>ag; `cdk synth` (<b>gene</b>rate <b>t</b>he <b>temp</b>late) <b>a</b>nd `cdk diff` (<b>comp</b>are <b>wi</b>th <b>depl</b>oyed) <b>i</b>n CI.

**CloudFormation validation.** `aws cloudformation validate-template` (<b>syn</b>tax), **cfn-lint** (<b>sch</b>ema <b>a</b>nd <b>be</b>st-<b>prac</b>tice <b>lint</b>ing), **CloudFormation Guard** (`cfn-guard validate`: <b>pol</b>icy-<b>a</b>s-<b>co</b>de <b>rul</b>es, <b>e</b>.<b>g</b>. <b>a</b>ll <b>buck</b>ets <b>mu</b>st <b>b</b>e <b>encry</b>pted), **change sets** (<b>prev</b>iew <b>chan</b>ges), **TaskCat** (<b>te</b>st-<b>dep</b>loy <b>templ</b>ates <b>i</b>n <b>mult</b>iple <b>Regi</b>ons), <b>sta</b>ck **drift detection** (<b>fi</b>nd <b>man</b>ual <b>chan</b>ges <b>aft</b>er <b>deplo</b>yment) <b>a</b>nd **hooks** <b>f</b>or <b>proac</b>tive <b>che</b>cks.

**Exam traps**
- "<b>R</b>un <b>a</b> <b>Lam</b>bda <b>loca</b>lly <b>wi</b>th <b>a</b> <b>sam</b>ple S3 <b>eve</b>nt" → **`sam local generate-event s3 put` + `sam local invoke -e`**.
- "<b>Te</b>st <b>th</b>at <b>o</b>ur CDK <b>sta</b>ck <b>crea</b>tes <b>a</b>n <b>encry</b>pted <b>buc</b>ket" → **CDK assertions** (<b>fi</b>ne-<b>grai</b>ned).
- "<b>Det</b>ect <b>unexp</b>ected <b>temp</b>late <b>chan</b>ges" → **snapshot test**.
- "<b>Enfo</b>rce <b>rul</b>es <b>o</b>n <b>templ</b>ates <b>i</b>n CI" → **cfn-guard / cfn-lint**.

### Mock APIs for external dependencies (skill 3.2.2)

**What it is and why.** <b>Yo</b>ur <b>co</b>de <b>oft</b>en <b>cal</b>ls <b>somet</b>hing <b>y</b>ou <b>d</b>o <b>n</b>ot <b>cont</b>rol <b>o</b>r <b>th</b>at <b>do</b>es <b>n</b>ot <b>exi</b>st <b>y</b>et (<b>a</b> <b>thi</b>rd-<b>par</b>ty <b>paym</b>ent API, <b>a</b> <b>back</b>end <b>anot</b>her <b>te</b>am <b>i</b>s <b>sti</b>ll <b>buil</b>ding). <b>A</b> **mock API** <b>imit</b>ates <b>i</b>t <b>wi</b>th <b>predic</b>table <b>answ</b>ers <b>s</b>o <b>y</b>ou <b>c</b>an <b>bui</b>ld <b>a</b>nd <b>te</b>st <b>with</b>out <b>wait</b>ing <b>o</b>r <b>pay</b>ing, <b>a</b>nd <b>s</b>o <b>y</b>ou <b>c</b>an <b>simu</b>late <b>err</b>ors <b>th</b>at <b>a</b>re <b>ha</b>rd <b>t</b>o <b>trig</b>ger <b>o</b>n <b>t</b>he <b>re</b>al <b>thi</b>ng.

- **API Gateway mock integrations**: <b>a</b>n <b>endp</b>oint <b>retu</b>rns <b>a</b> <b>confi</b>gured <b>resp</b>onse (<b>integr</b>ation <b>resp</b>onse <b>wi</b>th <b>a</b> <b>mapp</b>ing <b>temp</b>late <b>a</b>nd <b>sta</b>tus <b>co</b>de) **without calling any backend**. <b>Fro</b>nt-<b>e</b>nd <b>o</b>r <b>depen</b>dent <b>tea</b>ms <b>c</b>an <b>deve</b>lop <b>bef</b>ore <b>t</b>he <b>re</b>al <b>serv</b>ice <b>exi</b>sts, <b>o</b>r <b>simu</b>late <b>a</b> <b>thi</b>rd-<b>par</b>ty API, <b>inclu</b>ding <b>err</b>or <b>cod</b>es <b>cho</b>sen <b>v</b>ia <b>requ</b>est <b>param</b>eters/<b>templ</b>ates.
- **Other mocking options**: <b>un</b>it-<b>te</b>st <b>moc</b>ks <b>o</b>f SDK <b>clie</b>nts (<b>mo</b>to, <b>Stub</b>ber, <b>a</b>ws-<b>s</b>dk-<b>cli</b>ent-<b>mo</b>ck), **WireMock**/<b>loc</b>al <b>stu</b>bs, **Lambda functions acting as fake backends**, <b>St</b>ep <b>Funct</b>ions **mocked service integrations** (<b>St</b>ep <b>Funct</b>ions <b>Loc</b>al <b>mo</b>ck <b>con</b>fig) <b>a</b>nd <b>t</b>he `TestState` API, DynamoDB <b>Loc</b>al, LocalStack (<b>thi</b>rd <b>par</b>ty), <b>cont</b>ract <b>tes</b>ts <b>agai</b>nst OpenAPI <b>defini</b>tions, <b>a</b>nd **AWS Fault Injection Service** <b>t</b>o <b>delibe</b>rately <b>inj</b>ect <b>fail</b>ures <b>i</b>n <b>integr</b>ation <b>enviro</b>nments <b>a</b>nd <b>s</b>ee <b>h</b>ow <b>t</b>he <b>a</b>pp <b>beha</b>ves.

**Exam traps**
- "<b>Fro</b>nt-<b>e</b>nd <b>te</b>am <b>nee</b>ds <b>t</b>he API <b>bef</b>ore <b>t</b>he <b>back</b>end <b>i</b>s <b>bui</b>lt" → **API Gateway mock integration**.
- "<b>Un</b>it <b>te</b>st <b>co</b>de <b>th</b>at <b>cal</b>ls DynamoDB <b>with</b>out AWS" → **mock the SDK client** (<b>o</b>r DynamoDB <b>Loc</b>al).

### Application test events (skill 3.2.3)

**What it is.** <b>A</b> <b>Lam</b>bda <b>func</b>tion <b>i</b>s <b>ju</b>st <b>a</b> <b>func</b>tion <b>th</b>at <b>rece</b>ives <b>a</b>n **event** (<b>a</b> JSON <b>docu</b>ment <b>descr</b>ibing <b>wh</b>at <b>trigg</b>ered <b>i</b>t). <b>A</b> **test event** <b>i</b>s <b>a</b> <b>ha</b>nd-<b>ma</b>de <b>sam</b>ple <b>o</b>f <b>th</b>at JSON, <b>s</b>o <b>y</b>ou <b>c</b>an <b>r</b>un <b>t</b>he <b>func</b>tion <b>with</b>out <b>t</b>he <b>re</b>al <b>trig</b>ger. <b>T</b>he <b>sha</b>pe <b>mu</b>st <b>mat</b>ch <b>wh</b>at <b>t</b>he <b>re</b>al <b>sou</b>rce <b>sen</b>ds, <b>other</b>wise <b>yo</b>ur <b>te</b>st <b>pro</b>ves <b>noth</b>ing.

- **Lambda console test events**: JSON <b>payl</b>oads (<b>priv</b>ate, <b>o</b>r **shareable** <b>on</b>es <b>sto</b>red <b>i</b>n <b>t</b>he <b>acco</b>unt <b>v</b>ia <b>t</b>he EventBridge <b>sch</b>ema <b>regi</b>stry), <b>wi</b>th <b>templ</b>ates <b>p</b>er <b>sou</b>rce (API <b>Gate</b>way <b>pro</b>xy, S3 <b>p</b>ut, <b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice [SQS], <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice [SNS], DynamoDB <b>Stre</b>ams, <b>Kine</b>sis, EventBridge, <b>Cogn</b>ito <b>trig</b>gers).
- **CLI**: `aws lambda invoke --function-name f --payload fileb://event.json out.json` (CLI v2 <b>nee</b>ds `--cli-binary-format raw-in-base64-out` <b>f</b>or <b>r</b>aw JSON <b>wi</b>th `file://`); `--invocation-type Event` <b>f</b>or <b>asy</b>nc; `--qualifier prod` <b>f</b>or <b>a</b>n <b>ali</b>as; `--log-type Tail` <b>retu</b>rns <b>t</b>he <b>la</b>st 4 KB <b>o</b>f <b>lo</b>gs (base64-<b>enco</b>ded).
- **SAM**: `sam local generate-event`, `sam local invoke -e`, `sam remote invoke --event-file`.
- **API Gateway console "Test"** <b>f</b>or <b>a</b> <b>met</b>hod: <b>sup</b>ply <b>pa</b>th/<b>que</b>ry/<b>head</b>ers/<b>bo</b>dy <b>a</b>nd <b>s</b>ee <b>t</b>he <b>integr</b>ation <b>requ</b>est/<b>resp</b>onse <b>a</b>nd <b>lo</b>gs **without deploying**; <b>al</b>so <b>t</b>he `test-invoke-method` API.
- **Shape matters**: API <b>Gate</b>way <b>pro</b>xy <b>eve</b>nt (`body` <b>str</b>ing, `pathParameters`, `queryStringParameters`, `headers`, `requestContext`); SQS <b>eve</b>nt (`Records[].body`, `messageId`, `receiptHandle`); S3 <b>eve</b>nt (`Records[].s3.bucket.name`, URL-<b>enco</b>ded `object.key`); <b>Kine</b>sis (`Records[].kinesis.data`, base64); DynamoDB <b>Stre</b>ams (`Records[].dynamodb.NewImage`, <b>typ</b>ed JSON); EventBridge (`detail-type`, `source`, `detail`).

**Exam traps**
- "<b>Simu</b>late <b>a</b>n SQS-<b>trigg</b>ered <b>invoc</b>ation" → <b>te</b>st <b>eve</b>nt <b>wi</b>th <b>t</b>he **SQS event structure**.
- "<b>Te</b>st <b>a</b>n API <b>met</b>hod <b>with</b>out <b>deplo</b>ying" → **API Gateway console test**.

### Application environments (skill 3.2.4) `[also: DOP]`

**What it is.** <b>A</b>n **environment** <b>i</b>s <b>a</b> <b>comp</b>lete, <b>sepa</b>rate <b>co</b>py <b>o</b>f <b>yo</b>ur <b>a</b>pp (<b>d</b>ev, <b>te</b>st, <b>stag</b>ing, <b>pr</b>od) <b>s</b>o <b>chan</b>ges <b>a</b>re <b>pro</b>ven <b>saf</b>ely <b>bef</b>ore <b>reac</b>hing <b>re</b>al <b>use</b>rs. AWS <b>off</b>ers <b>seve</b>ral <b>wa</b>ys <b>t</b>o <b>mod</b>el <b>enviro</b>nments:

- **Lambda aliases**: `dev`, `test`, `prod` <b>alia</b>ses <b>poin</b>ting <b>a</b>t <b>func</b>tion <b>vers</b>ions. <b>Eve</b>nt <b>sour</b>ces <b>a</b>nd API <b>sta</b>ges <b>tar</b>get <b>alia</b>ses; <b>y</b>ou **promote by moving the alias**; **weighted aliases** <b>gi</b>ve <b>cana</b>ries.
- **Container image tags**: <b>prom</b>ote <b>b</b>y <b>r</b>e-<b>tagg</b>ing <b>t</b>he <b>sa</b>me <b>ima</b>ge <b>dig</b>est (`build-123` → `staging` → `prod`) <b>o</b>r <b>dep</b>loy <b>b</b>y <b>dig</b>est <b>p</b>er <b>enviro</b>nment.
- **AWS Amplify (Hosting)**: <b>G</b>it-<b>bas</b>ed CI/CD <b>f</b>or <b>w</b>eb <b>fro</b>nt <b>en</b>ds <b>a</b>nd <b>fu</b>ll-<b>sta</b>ck <b>ap</b>ps. **Branches map to environments** (`main` → <b>pr</b>od, `dev` → <b>d</b>ev); **pull request previews** <b>cre</b>ate <b>a</b> <b>tempo</b>rary <b>enviro</b>nment <b>p</b>er PR; **Gen 2 sandboxes** <b>gi</b>ve <b>ea</b>ch <b>devel</b>oper <b>a</b> <b>pers</b>onal <b>clo</b>ud <b>back</b>end; <b>al</b>so <b>pass</b>word-<b>prote</b>cted <b>bran</b>ches, <b>enviro</b>nment <b>varia</b>bles <b>p</b>er <b>bra</b>nch, <b>subdo</b>mains <b>p</b>er <b>bra</b>nch, <b>ato</b>mic <b>deploy</b>ments <b>a</b>nd <b>roll</b>back <b>t</b>o <b>prev</b>ious <b>bui</b>lds.
- **AWS Copilot**: <b>a</b> CLI <b>f</b>or ECS/<b>A</b>pp <b>Run</b>ner. **Applications** <b>cont</b>ain **environments** (`copilot env init/deploy`: <b>a</b> <b>sepa</b>rate VPC/<b>clus</b>ter <b>p</b>er <b>enviro</b>nment, <b>e</b>.<b>g</b>. <b>te</b>st <b>a</b>nd <b>pr</b>od) <b>whi</b>ch <b>r</b>un **services** (<b>lo</b>ad-<b>bala</b>nced <b>w</b>eb, <b>back</b>end, <b>wor</b>ker, <b>requ</b>est-<b>dri</b>ven) <b>a</b>nd **jobs**. `copilot svc deploy --env test` <b>depl</b>oys <b>t</b>o <b>a</b>n <b>enviro</b>nment; `copilot pipeline init/deploy` <b>bui</b>lds <b>a</b> CodePipeline <b>acr</b>oss <b>enviro</b>nments. <b>Manif</b>ests <b>a</b>re YAML <b>A</b>in't <b>Mar</b>kup <b>Lang</b>uage (YAML); <b>Copi</b>lot <b>gener</b>ates CloudFormation.
- **API Gateway**: <b>sepa</b>rate **stages** <b>o</b>r <b>sepa</b>rate APIs <b>p</b>er <b>enviro</b>nment; <b>sta</b>ge <b>varia</b>bles <b>bi</b>nd <b>ea</b>ch <b>t</b>o <b>i</b>ts <b>o</b>wn <b>back</b>end.
- **IaC per environment**: <b>t</b>he <b>sa</b>me <b>temp</b>late <b>wi</b>th <b>p</b>er-<b>enviro</b>nment <b>param</b>eters (SAM `samconfig.toml` <b>enviro</b>nments, CDK <b>sta</b>ges/`Environment` <b>obje</b>cts, CloudFormation <b>sta</b>cks <b>p</b>er <b>acco</b>unt), <b>idea</b>lly <b>i</b>n **separate AWS accounts** <b>p</b>er <b>enviro</b>nment (<b>bla</b>st-<b>rad</b>ius <b>isola</b>tion).

**Exam traps**
- "<b>Eve</b>ry <b>feat</b>ure <b>bra</b>nch <b>ge</b>ts <b>i</b>ts <b>o</b>wn <b>prev</b>iew <b>o</b>f <b>t</b>he <b>w</b>eb <b>a</b>pp" → **Amplify branch/PR previews**.
- "<b>Dep</b>loy <b>a</b> <b>contain</b>erized <b>serv</b>ice <b>t</b>o <b>te</b>st <b>th</b>en <b>pr</b>od <b>enviro</b>nments <b>wi</b>th <b>a</b> <b>sim</b>ple CLI" → **AWS Copilot environments**.
- "<b>Poi</b>nt <b>pr</b>od <b>traf</b>fic <b>t</b>o <b>a</b> <b>valid</b>ated <b>Lam</b>bda <b>vers</b>ion" → **alias**.

### AI tools for testing (skill 3.2.5)

**What it is.** AI <b>cod</b>ing <b>assis</b>tants <b>c</b>an <b>wri</b>te <b>a</b>nd <b>r</b>un <b>tes</b>ts, <b>n</b>ot <b>ju</b>st <b>applic</b>ation <b>co</b>de.

- **What they do**: **generate unit tests** <b>fr</b>om <b>co</b>de <b>o</b>r <b>spe</b>cs (<b>ed</b>ge <b>cas</b>es, <b>moc</b>ks); **generate integration/API tests** <b>fr</b>om OpenAPI <b>spe</b>cs; **increase coverage** <b>b</b>y <b>find</b>ing <b>unte</b>sted <b>pat</b>hs (**coverage** = <b>t</b>he <b>sha</b>re <b>o</b>f <b>co</b>de <b>th</b>at <b>tes</b>ts <b>exec</b>ute); **analyze test failures** (<b>expl</b>ain <b>sta</b>ck <b>tra</b>ces, <b>sugg</b>est <b>fix</b>es); **automate regression suites** (<b>r</b>e-<b>r</b>un <b>o</b>ld <b>tes</b>ts <b>o</b>n <b>eve</b>ry <b>cha</b>nge <b>t</b>o <b>ens</b>ure <b>noth</b>ing <b>bro</b>ke, <b>a</b>nd <b>tri</b>age <b>fail</b>ures); <b>prod</b>uce <b>te</b>st <b>da</b>ta; <b>ke</b>ep <b>tes</b>ts <b>upda</b>ted <b>a</b>s <b>co</b>de <b>chan</b>ges.
- **Kiro**: <b>sp</b>ec-<b>dri</b>ven <b>develo</b>pment <b>prod</b>uces **acceptance criteria** <b>th</b>at <b>bec</b>ome <b>tes</b>ts; **agent hooks** <b>c</b>an <b>cre</b>ate/<b>upd</b>ate <b>tes</b>ts <b>wh</b>en <b>fil</b>es <b>a</b>re <b>sav</b>ed <b>o</b>r <b>r</b>un <b>tes</b>ts <b>o</b>n <b>eve</b>nts; **headless mode in CI** <b>ru</b>ns <b>age</b>nt <b>tas</b>ks (<b>f</b>ix <b>fail</b>ing <b>tes</b>ts, <b>wri</b>te <b>miss</b>ing <b>tes</b>ts) <b>ins</b>ide <b>pipel</b>ines; <b>stee</b>ring <b>fil</b>es <b>enfo</b>rce <b>test</b>ing <b>conven</b>tions; <b>Mod</b>el <b>Cont</b>ext <b>Prot</b>ocol (MCP) <b>conn</b>ects <b>te</b>st <b>too</b>ls.
- **In CI/CD**: <b>r</b>un AI-<b>gener</b>ated <b>tes</b>ts <b>li</b>ke <b>a</b>ny <b>oth</b>ers <b>i</b>n **CodeBuild**, <b>wi</b>th **test reports** (JUnit/<b>Cucu</b>mber/NUnit <b>a</b>nd <b>co</b>de <b>cove</b>rage <b>repo</b>rts) <b>visi</b>ble <b>i</b>n <b>t</b>he <b>cons</b>ole; <b>ga</b>te <b>mer</b>ges <b>o</b>n <b>pa</b>ss <b>ra</b>te <b>a</b>nd <b>cove</b>rage.
- **Guardrails for you**: <b>rev</b>iew AI-<b>gener</b>ated <b>tes</b>ts <b>f</b>or <b>meani</b>ngful <b>asser</b>tions (<b>n</b>ot <b>ju</b>st <b>tes</b>ts <b>th</b>at <b>alw</b>ays <b>pa</b>ss), <b>ke</b>ep <b>secr</b>ets <b>a</b>nd <b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation (PII) <b>o</b>ut <b>o</b>f <b>te</b>st <b>da</b>ta, <b>a</b>nd <b>ke</b>ep <b>hum</b>ans <b>appro</b>ving <b>mer</b>ges.

**Exam traps**
- "<b>Automat</b>ically <b>gene</b>rate <b>un</b>it <b>tes</b>ts <b>f</b>or <b>n</b>ew <b>co</b>de <b>a</b>nd <b>r</b>un <b>th</b>em <b>i</b>n <b>t</b>he <b>pipe</b>line" → **AI tool (Kiro hooks/specs) + CodeBuild test reports**.
- "<b>Expl</b>ain <b>w</b>hy <b>tes</b>ts <b>fa</b>il <b>aft</b>er <b>a</b> <b>cha</b>nge" → AI-<b>assi</b>sted <b>te</b>st <b>res</b>ult <b>anal</b>ysis.

---

## Task 3.3: Deploy code with AWS CI/CD services

**CI/CD in plain English.** **Continuous Integration (CI)**: <b>eve</b>ry <b>co</b>de <b>cha</b>nge <b>i</b>s <b>automat</b>ically <b>bui</b>lt <b>a</b>nd <b>tes</b>ted, <b>s</b>o <b>prob</b>lems <b>surf</b>ace <b>wit</b>hin <b>minu</b>tes. **Continuous Delivery/Deployment (CD)**: <b>eve</b>ry <b>cha</b>nge <b>th</b>at <b>pas</b>ses <b>i</b>s <b>automat</b>ically <b>rele</b>ased (<b>o</b>r <b>rea</b>dy <b>t</b>o <b>rele</b>ase) <b>t</b>o <b>enviro</b>nments. <b>Toge</b>ther <b>th</b>ey <b>repl</b>ace <b>man</b>ual, <b>err</b>or-<b>pro</b>ne <b>rele</b>ases <b>wi</b>th <b>a</b> <b>repea</b>table **pipeline**. AWS's <b>tool</b>set: **CodeBuild** <b>bui</b>lds <b>a</b>nd <b>tes</b>ts, **CodeDeploy** <b>rol</b>ls <b>o</b>ut <b>co</b>de, **CodePipeline** <b>conn</b>ects <b>t</b>he <b>sta</b>ges.

### Lambda packaging methods (skill 3.3.1) `[also: DOP]`

**What it is.** <b>Lam</b>bda <b>nee</b>ds <b>yo</b>ur <b>co</b>de <b>deliv</b>ered <b>a</b>s <b>eit</b>her <b>a</b> **.zip archive** <b>o</b>r <b>a</b> **container image**; **layers** <b>a</b>dd <b>sha</b>red <b>libra</b>ries.

| <b>Met</b>hod | <b>Lim</b>its | <b>U</b>se <b>wh</b>en |
|---|---|---|
| **.zip archive** | **50 MB zipped** <b>dir</b>ect <b>upl</b>oad; **250 MB unzipped** (<b>inclu</b>ding <b>lay</b>ers) <b>v</b>ia S3 | <b>Mo</b>st <b>funct</b>ions; <b>fast</b>est <b>co</b>ld <b>sta</b>rts <b>f</b>or <b>sma</b>ll <b>pack</b>ages |
| **Layers** | <b>U</b>p <b>t</b>o **5 layers**, <b>coun</b>ted <b>i</b>n 250 MB <b>unzi</b>pped | <b>Sha</b>re <b>depend</b>encies/<b>runt</b>imes <b>acr</b>oss <b>funct</b>ions; <b>sepa</b>rate <b>depen</b>dency <b>upda</b>tes <b>fr</b>om <b>co</b>de |
| **Container image** | <b>U</b>p <b>t</b>o **10 GB**, <b>sto</b>red <b>i</b>n **ECR** (<b>sa</b>me <b>acco</b>unt, <b>o</b>r <b>cro</b>ss-<b>acco</b>unt <b>wi</b>th <b>repos</b>itory <b>pol</b>icy); <b>mu</b>st <b>imple</b>ment <b>Lam</b>bda <b>Runt</b>ime API (AWS <b>ba</b>se <b>ima</b>ges <b>o</b>r <b>runt</b>ime <b>inter</b>face <b>cli</b>ent) | <b>Lar</b>ge <b>depend</b>encies (<b>Mach</b>ine <b>Lear</b>ning [ML] <b>libra</b>ries), <b>exis</b>ting <b>conta</b>iner <b>tool</b>ing, <b>cus</b>tom OS <b>pack</b>ages |

- **Deploy commands**: `aws lambda update-function-code --zip-file fileb://function.zip` (<b>o</b>r `--s3-bucket/--s3-key`, <b>o</b>r `--image-uri`); `publish-version`; `update-alias`. <b>Thro</b>ugh IaC: SAM `CodeUri` (<b>pack</b>aged <b>t</b>o S3 <b>b</b>y `sam deploy`), CDK `Code.fromAsset`, CloudFormation `Code.S3Bucket/S3Key/ImageUri`.
- **Optimization**: <b>excl</b>ude <b>d</b>ev <b>depend</b>encies <b>a</b>nd <b>tes</b>ts, <b>min</b>ify/<b>bun</b>dle (<b>esbu</b>ild), <b>u</b>se <b>lay</b>ers <b>f</b>or <b>b</b>ig <b>sha</b>red <b>libra</b>ries, arm64 <b>bui</b>lds, **SnapStart** <b>f</b>or <b>Ja</b>va/<b>Pyt</b>hon/.NET.

**Exam traps**
- "<b>Deplo</b>yment <b>pack</b>age <b>exce</b>eds 250 MB" → **container image**.
- "<b>Seve</b>ral <b>funct</b>ions <b>sha</b>re <b>a</b> 40 MB <b>libr</b>ary" → **layer**.

### Deploying containerized applications (skill 3.3.2) `[also: DOP, SAA]`

**The idea.** <b>Conta</b>iners <b>ne</b>ed <b>somet</b>hing <b>t</b>o **run** <b>th</b>em, <b>rest</b>art <b>th</b>em <b>i</b>f <b>th</b>ey <b>d</b>ie, <b>a</b>nd <b>spr</b>ead <b>th</b>em <b>acr</b>oss <b>mach</b>ines: <b>a</b>n **orchestrator**. AWS <b>h</b>as <b>t</b>wo: **Amazon ECS** (<b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice, AWS's <b>o</b>wn, <b>simp</b>ler) <b>a</b>nd **Amazon EKS** (<b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice, <b>mana</b>ged <b>Kuber</b>netes, <b>t</b>he <b>indu</b>stry <b>stan</b>dard). <b>Eit</b>her <b>c</b>an <b>r</b>un <b>o</b>n **AWS Fargate**: <b>serve</b>rless <b>conta</b>iners <b>whe</b>re <b>y</b>ou <b>gi</b>ve CPU/<b>mem</b>ory <b>p</b>er <b>ta</b>sk <b>a</b>nd AWS <b>supp</b>lies <b>t</b>he <b>serv</b>ers.

**Amazon ECS.**
- <b>A</b> **task definition** <b>i</b>s <b>t</b>he <b>bluep</b>rint <b>f</b>or <b>runn</b>ing <b>yo</b>ur <b>conta</b>iners (<b>versi</b>oned **revisions**): `family`, <b>conta</b>iner <b>defini</b>tions (<b>ima</b>ge, <b>c</b>pu/<b>mem</b>ory, <b>po</b>rt <b>mapp</b>ings, <b>enviro</b>nment, **secrets**, <b>l</b>og <b>configu</b>ration `awslogs`/FireLens, <b>hea</b>lth <b>che</b>ck, `essential` <b>fl</b>ag), `networkMode` (**`awsvpc`** <b>i</b>s <b>requ</b>ired <b>f</b>or <b>Farg</b>ate: <b>ea</b>ch <b>ta</b>sk <b>ge</b>ts <b>i</b>ts <b>o</b>wn <b>Elas</b>tic <b>Netw</b>ork <b>Inter</b>face [ENI] <b>a</b>nd <b>Secu</b>rity <b>Gro</b>up [SG]), <b>t</b>he **task role** (<b>permis</b>sions <b>f</b>or <b>yo</b>ur <b>a</b>pp) <b>a</b>nd **task execution role** (<b>permis</b>sions <b>f</b>or ECS <b>t</b>o <b>pu</b>ll <b>ima</b>ges/<b>wri</b>te <b>lo</b>gs/<b>fet</b>ch <b>secr</b>ets), `requiresCompatibilities` (`FARGATE`/`EC2`), <b>a</b>nd <b>ta</b>sk-<b>lev</b>el <b>Cent</b>ral <b>Proce</b>ssing <b>Un</b>it (CPU)/<b>mem</b>ory <b>f</b>or <b>Farg</b>ate.
- <b>A</b> **service** <b>kee</b>ps <b>a</b> **desired count** <b>o</b>f <b>tas</b>ks <b>runn</b>ing. <b>I</b>t <b>us</b>es <b>a</b> <b>lau</b>nch <b>ty</b>pe <b>o</b>r **capacity provider** (**Fargate**, <b>Farg</b>ate <b>Sp</b>ot, EC2 <b>Au</b>to <b>Scal</b>ing <b>gro</b>up [ASG] <b>provi</b>ders, ECS <b>Mana</b>ged <b>Insta</b>nces), <b>c</b>an <b>att</b>ach <b>a</b> <b>lo</b>ad <b>bala</b>ncer <b>tar</b>get <b>gro</b>up (`ip` <b>tar</b>get <b>ty</b>pe <b>f</b>or <b>aws</b>vpc), **service auto scaling**, <b>a</b>nd <b>serv</b>ice <b>disco</b>very/<b>Serv</b>ice <b>Conn</b>ect.
- **Deployment types**:
  - **Rolling update** (ECS <b>contr</b>oller): <b>repl</b>aces <b>tas</b>ks <b>gradu</b>ally. `minimumHealthyPercent` <b>a</b>nd `maximumPercent` <b>s</b>et <b>h</b>ow <b>ma</b>ny <b>tas</b>ks <b>m</b>ay <b>b</b>e <b>do</b>wn/<b>ext</b>ra <b>dur</b>ing <b>t</b>he <b>sw</b>ap. <b>A</b> **deployment circuit breaker** <b>sto</b>ps <b>a</b>nd **rolls back** <b>wh</b>en <b>n</b>ew <b>tas</b>ks <b>fa</b>il <b>t</b>o <b>rea</b>ch <b>ste</b>ady <b>sta</b>te; CloudWatch <b>ala</b>rm-<b>bas</b>ed <b>roll</b>back <b>i</b>s <b>al</b>so <b>avail</b>able.
  - ECS <b>nat</b>ive **blue/green** (<b>a</b>nd <b>lin</b>ear/<b>can</b>ary) <b>wi</b>th <b>lifec</b>ycle <b>hoo</b>ks.
  - **CodeDeploy blue/green**: <b>a</b>n `AppSpec` <b>wi</b>th `TaskDefinition`, <b>conta</b>iner <b>na</b>me/<b>po</b>rt; <b>a</b> <b>te</b>st <b>list</b>ener; <b>traf</b>fic <b>shif</b>ting <b>conf</b>igs `ECSCanary10Percent5Minutes`, `ECSLinear10PercentEvery1Minutes`, `ECSAllAtOnce`.
- **To ship a new image**: <b>regi</b>ster <b>a</b> <b>n</b>ew <b>ta</b>sk <b>defin</b>ition <b>revi</b>sion → `update-service --task-definition family:rev` (<b>o</b>r `--force-new-deployment` <b>wh</b>en <b>usi</b>ng <b>a</b> <b>muta</b>ble <b>t</b>ag).

**Amazon EKS.** <b>Y</b>ou <b>desc</b>ribe <b>desi</b>red <b>sta</b>te <b>i</b>n <b>Kuber</b>netes **manifests** (YAML): <b>a</b> `Deployment` (<b>repl</b>icas, <b>p</b>od <b>temp</b>late, **rolling update** <b>stra</b>tegy <b>wi</b>th `maxSurge`/`maxUnavailable`, <b>readi</b>ness/<b>live</b>ness <b>pro</b>bes: **readiness** <b>sa</b>ys "<b>rea</b>dy <b>f</b>or <b>traf</b>fic", **liveness** <b>sa</b>ys "<b>sti</b>ll <b>ali</b>ve, <b>el</b>se <b>rest</b>art"), `Service`, `Ingress` (<b>t</b>he AWS <b>Lo</b>ad <b>Bala</b>ncer <b>Contr</b>oller <b>crea</b>tes <b>a</b>n <b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer [ALB]), `ConfigMap`/`Secret`, `HorizontalPodAutoscaler`. <b>App</b>ly <b>wi</b>th `kubectl apply -f`, **Helm** <b>cha</b>rts, <b>o</b>r GitOps (<b>Ar</b>go CD/<b>Fl</b>ux). `kubectl rollout status/undo` <b>che</b>cks <b>o</b>r <b>reve</b>rts <b>a</b> <b>roll</b>out. <b>Po</b>ds <b>g</b>et AWS <b>permis</b>sions <b>v</b>ia **EKS Pod Identity** / IAM <b>Rol</b>es <b>f</b>or <b>Serv</b>ice <b>Acco</b>unts (IRSA). **Fargate profiles** <b>r</b>un <b>po</b>ds <b>with</b>out <b>mana</b>ging <b>nod</b>es.

**AWS Fargate.** <b>Serve</b>rless <b>conta</b>iners <b>f</b>or ECS/EKS: <b>spec</b>ify CPU/<b>mem</b>ory <b>p</b>er <b>ta</b>sk/<b>p</b>od; <b>n</b>o <b>insta</b>nces <b>t</b>o <b>man</b>age; `awsvpc` <b>netwo</b>rking; <b>ephem</b>eral <b>stor</b>age 20 GB <b>b</b>y <b>defa</b>ult (<b>u</b>p <b>t</b>o 200 GB); <b>plat</b>form <b>vers</b>ions.

**Exam traps**
- "<b>Upd</b>ate <b>a</b>n ECS <b>serv</b>ice <b>t</b>o <b>a</b> <b>n</b>ew <b>ima</b>ge <b>wi</b>th <b>ze</b>ro <b>down</b>time" → <b>n</b>ew **task definition revision** + <b>roll</b>ing <b>upd</b>ate <b>wi</b>th <b>heal</b>thy-<b>perc</b>ent <b>sett</b>ings.
- "<b>Automat</b>ically <b>ro</b>ll <b>ba</b>ck <b>fail</b>ing ECS <b>deploy</b>ments" → **deployment circuit breaker**.
- "<b>Can</b>ary <b>traf</b>fic <b>shif</b>ting <b>f</b>or ECS" → **CodeDeploy blue/green** (<b>o</b>r ECS <b>nat</b>ive <b>can</b>ary).
- "<b>Kuber</b>netes <b>roll</b>out <b>wi</b>th <b>n</b>o <b>unavai</b>lable <b>po</b>ds" → `maxUnavailable: 0`.

### Infrastructure as code templates (skill 3.3.3) `[also: DOP]`

**CloudFormation.**
- <b>A</b> <b>temp</b>late <b>h</b>as <b>sect</b>ions: `Parameters` (<b>inp</b>uts), `Mappings` (<b>loo</b>kup <b>tab</b>les), `Conditions`, `Resources` (<b>t</b>he <b>thi</b>ngs <b>t</b>o <b>cre</b>ate), `Outputs`/<b>expo</b>rts.
- **Intrinsic functions**: `Ref`, `Fn::GetAtt`, `Fn::Sub`, `Fn::ImportValue`, `Fn::If`; <b>pse</b>udo <b>param</b>eters (<b>e</b>.<b>g</b>. <b>reg</b>ion, <b>acco</b>unt ID).
- **Change sets** <b>prev</b>iew <b>wh</b>at <b>a</b>n <b>upd</b>ate <b>wi</b>ll <b>d</b>o. **Stack updates** <b>m</b>ay <b>b</b>e "<b>n</b>o <b>interr</b>uption" <b>o</b>r <b>requ</b>ire **replacement** <b>o</b>f <b>a</b> <b>reso</b>urce. `DeletionPolicy` <b>prot</b>ects <b>resou</b>rces <b>o</b>n <b>sta</b>ck <b>dele</b>tion. **Nested stacks** <b>a</b>nd **cross-stack references** <b>struc</b>ture <b>b</b>ig <b>syst</b>ems. **Dynamic references** <b>pu</b>ll <b>secr</b>ets <b>a</b>t <b>dep</b>loy <b>ti</b>me.
- <b>Comm</b>ands: `aws cloudformation deploy` (<b>cre</b>ate/<b>upd</b>ate <b>thro</b>ugh <b>a</b> <b>cha</b>nge <b>s</b>et) <b>a</b>nd `package` (<b>upl</b>oad <b>loc</b>al <b>artif</b>acts <b>t</b>o S3 <b>a</b>nd <b>rewr</b>ite <b>t</b>he <b>pat</b>hs <b>i</b>n <b>t</b>he <b>temp</b>late).
- **Capabilities** <b>a</b>re <b>acknowle</b>dgements <b>requ</b>ired <b>f</b>or <b>ris</b>ky <b>feat</b>ures: `CAPABILITY_IAM`, `CAPABILITY_NAMED_IAM`, <b>a</b>nd **`CAPABILITY_AUTO_EXPAND`** (<b>f</b>or SAM <b>trans</b>forms/<b>mac</b>ros).

**SAM templates.** <b>Short</b>hand <b>serve</b>rless <b>resou</b>rces <b>th</b>at <b>t</b>he SAM <b>trans</b>form <b>expa</b>nds <b>in</b>to <b>fu</b>ll CloudFormation. <b>Funct</b>ions <b>decl</b>are `Events` (<b>A</b>pi, HttpApi, S3, SQS, <b>Kine</b>sis, DynamoDB, <b>Sche</b>dule, EventBridgeRule, SNS). **`AutoPublishAlias`** <b>publi</b>shes <b>a</b> <b>n</b>ew <b>vers</b>ion <b>a</b>nd <b>upda</b>tes <b>t</b>he <b>ali</b>as <b>o</b>n <b>eve</b>ry <b>dep</b>loy; **`DeploymentPreference`** (`Type: Canary10Percent5Minutes | Linear10PercentEvery1Minute | AllAtOnce...`, `Alarms`, `Hooks: PreTraffic/PostTraffic`) <b>us</b>es **CodeDeploy** <b>t</b>o <b>shi</b>ft <b>traf</b>fic <b>gradu</b>ally. <b>Al</b>so `Globals`, `Layers`, `Policies`.

**CDK.** <b>Const</b>ructs → `cdk synth` → CloudFormation; `cdk deploy`; **CDK Pipelines** <b>f</b>or <b>se</b>lf-<b>upda</b>ting <b>pipel</b>ines.

**Exam traps**
- "<b>Gradu</b>ally <b>shi</b>ft <b>traf</b>fic <b>t</b>o <b>n</b>ew <b>Lam</b>bda <b>co</b>de <b>wi</b>th <b>autom</b>atic <b>roll</b>back <b>o</b>n <b>ala</b>rms <b>i</b>n <b>a</b> SAM <b>a</b>pp" → **`AutoPublishAlias` + `DeploymentPreference`**.
- "<b>Pack</b>age <b>loc</b>al <b>Lam</b>bda <b>co</b>de <b>f</b>or <b>a</b> CloudFormation <b>dep</b>loy" → **`cloudformation package`** / `sam deploy`.
- "<b>Dep</b>loy <b>fai</b>ls: <b>requ</b>ires CAPABILITY_AUTO_EXPAND" → <b>acknow</b>ledge <b>i</b>t <b>f</b>or <b>trans</b>forms.

### AWS CodeDeploy (skill 3.3.4) `[also: DOP]`

**What it is.** CodeDeploy <b>i</b>s <b>t</b>he <b>serv</b>ice <b>th</b>at **rolls a new version of your application out to its runtime** (EC2/<b>o</b>n-<b>prem</b>ises <b>serv</b>ers, <b>Lam</b>bda <b>funct</b>ions, ECS <b>serv</b>ices) <b>i</b>n <b>a</b> <b>contr</b>olled <b>w</b>ay: <b>repla</b>cing <b>insta</b>nces <b>i</b>n <b>batc</b>hes, <b>shif</b>ting <b>traf</b>fic <b>gradu</b>ally, <b>runn</b>ing <b>valid</b>ation <b>scri</b>pts, <b>a</b>nd <b>roll</b>ing <b>ba</b>ck <b>automat</b>ically <b>i</b>f <b>somet</b>hing <b>fai</b>ls. <b>I</b>t <b>do</b>es <b>n</b>ot <b>bui</b>ld <b>o</b>r <b>te</b>st; <b>i</b>t <b>on</b>ly <b>depl</b>oys.

**Building blocks.** <b>A</b>n **application** <b>cont</b>ains **deployment groups** (<b>t</b>he <b>targ</b>ets: EC2 <b>ta</b>gs/<b>Au</b>to <b>Scal</b>ing <b>gro</b>ups [ASGs], <b>o</b>n-<b>pr</b>em <b>insta</b>nces, <b>Lam</b>bda <b>funct</b>ions <b>o</b>r ECS <b>serv</b>ices; <b>pl</b>us <b>t</b>he <b>serv</b>ice <b>ro</b>le, <b>lo</b>ad <b>bala</b>ncer, <b>roll</b>back <b>a</b>nd <b>ala</b>rm <b>sett</b>ings). <b>A</b> **deployment configuration** <b>defi</b>nes <b>t</b>he <b>pa</b>ce. <b>A</b> **revision** <b>i</b>s <b>t</b>he <b>thi</b>ng <b>depl</b>oyed (<b>a</b>n S3 <b>bun</b>dle <b>o</b>r GitHub <b>com</b>mit <b>f</b>or EC2; <b>a</b>n AppSpec <b>f</b>or <b>Lam</b>bda/ECS).

**EC2 / on-premises.**
- <b>T</b>he **CodeDeploy agent** <b>mu</b>st <b>b</b>e <b>insta</b>lled <b>a</b>nd <b>runn</b>ing <b>o</b>n <b>ea</b>ch <b>inst</b>ance (<b>i</b>t <b>pol</b>ls CodeDeploy <b>f</b>or <b>wo</b>rk).
- **`appspec.yml`** <b>si</b>ts <b>a</b>t <b>t</b>he <b>bun</b>dle <b>ro</b>ot. `files` <b>m</b>ap <b>sou</b>rce → <b>destin</b>ation, `permissions` <b>s</b>et <b>owner</b>ship, <b>a</b>nd **lifecycle event hooks** <b>r</b>un <b>yo</b>ur <b>scri</b>pts <b>i</b>n <b>th</b>is <b>ord</b>er: `ApplicationStop` → `DownloadBundle` → `BeforeInstall` → `Install` → `AfterInstall` → `ApplicationStart` → `ValidateService`. <b>Wi</b>th <b>a</b> <b>lo</b>ad <b>bala</b>ncer <b>the</b>re <b>a</b>re <b>al</b>so `BeforeBlockTraffic`/`BlockTraffic`/`AfterBlockTraffic` <b>a</b>nd `BeforeAllowTraffic`/`AllowTraffic`/`AfterAllowTraffic`. <b>Scri</b>pts <b>ta</b>ke <b>a</b> `timeout` <b>a</b>nd `runas`.
- **In-place** <b>deploy</b>ments <b>upd</b>ate <b>t</b>he <b>exis</b>ting <b>insta</b>nces, <b>usi</b>ng <b>conf</b>igs **`CodeDeployDefault.AllAtOnce`**, **`HalfAtATime`**, **`OneAtATime`** <b>o</b>r <b>a</b> <b>cus</b>tom <b>mini</b>mum-<b>heal</b>thy-<b>hos</b>ts <b>val</b>ue.
- **Blue/green** <b>f</b>or EC2 <b>crea</b>tes <b>n</b>ew <b>insta</b>nces (<b>a</b> <b>co</b>py <b>o</b>f <b>t</b>he ASG) <b>beh</b>ind <b>t</b>he <b>lo</b>ad <b>bala</b>ncer, <b>rero</b>utes <b>traf</b>fic, <b>th</b>en <b>termi</b>nates <b>o</b>r <b>kee</b>ps <b>t</b>he <b>orig</b>inal <b>on</b>es.

**Lambda.** <b>T</b>he AppSpec <b>nam</b>es <b>t</b>he <b>func</b>tion, <b>ali</b>as, <b>curr</b>ent <b>vers</b>ion <b>a</b>nd <b>tar</b>get <b>vers</b>ion. <b>Hoo</b>ks `BeforeAllowTraffic` / `AfterAllowTraffic` <b>r</b>un **Lambda validation functions** <b>th</b>at <b>rep</b>ort <b>wi</b>th `PutLifecycleEventHookExecutionStatus`. <b>Conf</b>igs: **`LambdaCanary10Percent5Minutes`** (10% <b>fir</b>st, <b>t</b>he <b>re</b>st <b>aft</b>er 5 <b>m</b>in; <b>al</b>so 10/15/30 <b>m</b>in <b>vari</b>ants), **`LambdaLinear10PercentEvery1Minute`** (<b>al</b>so 2/3/10 <b>m</b>in), **`LambdaAllAtOnce`**.

**ECS.** <b>Bl</b>ue/<b>gre</b>en <b>wi</b>th <b>a</b> <b>replac</b>ement <b>ta</b>sk <b>s</b>et, <b>a</b> <b>produ</b>ction <b>a</b>nd <b>a</b> **test listener**, <b>hoo</b>ks (`BeforeInstall`, `AfterInstall`, `AfterAllowTestTraffic`, `BeforeAllowTraffic`, `AfterAllowTraffic`), <b>a</b>nd <b>can</b>ary/<b>lin</b>ear/<b>a</b>ll-<b>a</b>t-<b>on</b>ce <b>conf</b>igs.

**Troubleshooting.** <b>Age</b>nt <b>lo</b>gs <b>o</b>n <b>insta</b>nces: `/opt/codedeploy-agent/deployment-root/deployment-logs/codedeploy-agent-deployments.log` <b>a</b>nd `/var/log/aws/codedeploy-agent/`. <b>T</b>he <b>cons</b>ole's <b>deplo</b>yment <b>eve</b>nts <b>sh</b>ow <b>whi</b>ch <b>ho</b>ok <b>fai</b>led. <b>Com</b>mon <b>cau</b>ses: <b>age</b>nt <b>n</b>ot <b>insta</b>lled/<b>runn</b>ing; <b>inst</b>ance <b>prof</b>ile <b>can</b>not <b>re</b>ad <b>t</b>he S3 <b>revi</b>sion; <b>a</b> <b>ho</b>ok <b>scr</b>ipt <b>exi</b>ts <b>n</b>on-<b>ze</b>ro <b>o</b>r <b>tim</b>es <b>o</b>ut; `ApplicationStop` <b>fai</b>ls <b>beca</b>use <b>t</b>he **previous** <b>revi</b>sion's <b>scr</b>ipt <b>i</b>s <b>bro</b>ken (<b>rede</b>ploy <b>wi</b>th `--ignore-application-stop-failures`); <b>wro</b>ng <b>fi</b>le <b>permis</b>sions; <b>hea</b>lth <b>che</b>ck <b>fail</b>ures <b>beh</b>ind <b>t</b>he <b>lo</b>ad <b>bala</b>ncer.

**Exam traps**
- "<b>Dep</b>loy <b>t</b>o 100 EC2 <b>insta</b>nces <b>o</b>ne <b>a</b>t <b>a</b> <b>ti</b>me" → **`OneAtATime`** <b>i</b>n-<b>pla</b>ce.
- "<b>R</b>un <b>a</b> <b>valid</b>ation <b>scr</b>ipt <b>aft</b>er <b>inst</b>all" → **`ValidateService`** <b>ho</b>ok.
- "<b>Lam</b>bda <b>can</b>ary <b>wi</b>th <b>autom</b>ated <b>tes</b>ts <b>bef</b>ore <b>shif</b>ting" → **`BeforeAllowTraffic` hook** + <b>can</b>ary <b>con</b>fig.
- "<b>Deplo</b>yment <b>fai</b>ls <b>a</b>t ApplicationStop" → <b>prev</b>ious <b>revi</b>sion's <b>scr</b>ipt; **ignore application stop failures**.

### AWS CodePipeline and CodeBuild (skill 3.3.5) `[also: DOP]`

**CodePipeline: the conveyor belt.** <b>A</b> **pipeline** <b>mod</b>els <b>yo</b>ur <b>rele</b>ase <b>proc</b>ess <b>a</b>s **stages** (<b>Sou</b>rce → <b>Bui</b>ld → <b>Te</b>st → <b>Appr</b>oval → <b>Dep</b>loy), <b>ea</b>ch <b>ma</b>de <b>o</b>f **actions** <b>th</b>at <b>r</b>un <b>sequen</b>tially <b>o</b>r <b>i</b>n <b>para</b>llel (`runOrder`). <b>Fil</b>es <b>pas</b>sed <b>betw</b>een <b>acti</b>ons <b>a</b>re **artifacts**, <b>sto</b>red <b>i</b>n <b>a</b>n **S3 artifact store** (<b>encry</b>pted <b>wi</b>th KMS; <b>cro</b>ss-<b>Reg</b>ion <b>acti</b>ons <b>ne</b>ed <b>a</b>n <b>arti</b>fact <b>buc</b>ket <b>p</b>er <b>Reg</b>ion).
- **Pipeline type V2** (<b>curr</b>ent): <b>pipe</b>line-<b>lev</b>el **variables**; **triggers** <b>wi</b>th <b>G</b>it <b>t</b>ag/<b>bra</b>nch/<b>fi</b>le-<b>pa</b>th <b>filt</b>ers <b>a</b>nd PR <b>eve</b>nts; <b>execu</b>tion <b>mod</b>es **QUEUED**, **SUPERSEDED**, **PARALLEL**.
- **Source providers**: GitHub/GitLab/<b>Bitbu</b>cket <b>v</b>ia **CodeConnections**, CodeCommit, **S3** (<b>a</b> <b>versi</b>oned <b>obj</b>ect), **ECR** (<b>ima</b>ge <b>pu</b>sh).
- **Build/test**: **CodeBuild** <b>o</b>r <b>Jenk</b>ins.
- **Deploy providers**: CloudFormation (<b>cre</b>ate/<b>upd</b>ate <b>sta</b>ck, <b>cha</b>nge <b>se</b>ts), CodeDeploy, **ECS** (<b>stan</b>dard <b>roll</b>ing <b>usi</b>ng `imagedefinitions.json`, <b>o</b>r **CodeDeploy blue/green** <b>usi</b>ng `imageDetail.json` + `appspec.yaml` + `taskdef.json`), <b>Elas</b>tic <b>Beans</b>talk, S3, <b>Lam</b>bda, AppConfig, <b>Serv</b>ice <b>Cata</b>log, ECR/EKS <b>dep</b>loy <b>acti</b>ons, <b>a</b>nd <b>a</b> <b>comm</b>ands <b>act</b>ion.
- **Manual approval** <b>act</b>ion: <b>noti</b>fies <b>v</b>ia <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice (SNS); <b>t</b>he <b>appr</b>over <b>nee</b>ds `codepipeline:PutApprovalResult`.
- **Cross-account deployments**: CloudFormation <b>acti</b>ons <b>wi</b>th <b>rol</b>es <b>i</b>n <b>t</b>he <b>tar</b>get <b>acco</b>unts; <b>a</b> **KMS customer managed key** <b>f</b>or <b>artif</b>acts, <b>sha</b>red <b>wi</b>th <b>tho</b>se <b>acco</b>unts.
- **Stage conditions / rollback**: <b>ro</b>ll <b>a</b> <b>sta</b>ge <b>ba</b>ck <b>automat</b>ically <b>o</b>n <b>fail</b>ure <b>t</b>o <b>t</b>he <b>la</b>st <b>succe</b>ssful <b>execu</b>tion; <b>ent</b>ry/<b>ex</b>it <b>condi</b>tions <b>usi</b>ng CloudWatch <b>ala</b>rms. **Notifications** <b>v</b>ia EventBridge/<b>notifi</b>cation <b>rul</b>es → SNS/<b>ch</b>at.
- **Multi-environment progression**: <b>Sou</b>rce → <b>Bui</b>ld → <b>Dep</b>loy-<b>D</b>ev → <b>Te</b>st → <b>Appr</b>oval → <b>Dep</b>loy-<b>Pr</b>od (<b>oft</b>en <b>t</b>o <b>sepa</b>rate <b>acco</b>unts).

**CodeBuild: the build machine.** <b>A</b> <b>ful</b>ly <b>mana</b>ged <b>serv</b>ice <b>th</b>at <b>ru</b>ns <b>yo</b>ur <b>bui</b>ld/<b>te</b>st <b>comm</b>ands <b>i</b>n <b>a</b> <b>fre</b>sh <b>conta</b>iner <b>a</b>nd <b>th</b>en <b>disap</b>pears (<b>y</b>ou <b>p</b>ay <b>p</b>er <b>bui</b>ld <b>min</b>ute).
- **`buildspec.yml`** <b>i</b>s <b>t</b>he <b>instru</b>ction <b>fi</b>le: `version: 0.2`; `env` (`variables`, **`parameter-store`**, **`secrets-manager`**, `exported-variables`); `phases` (`install` <b>wi</b>th `runtime-versions`, `pre_build`, `build`, `post_build`; `on-failure`); `artifacts` (<b>fil</b>es, `discard-paths`, `base-directory`, <b>secon</b>dary <b>artif</b>acts); `reports` (<b>te</b>st <b>a</b>nd <b>cove</b>rage <b>repo</b>rts); `cache` (S3 <b>o</b>r <b>loc</b>al: <b>Doc</b>ker <b>lay</b>ers, <b>sou</b>rce, <b>cus</b>tom <b>pat</b>hs).
- **Environment**: <b>mana</b>ged <b>ima</b>ges (<b>Ama</b>zon <b>Lin</b>ux, <b>Ubu</b>ntu, <b>Wind</b>ows, <b>a</b>rm) <b>o</b>r <b>cus</b>tom <b>ima</b>ges <b>fr</b>om ECR; <b>comp</b>ute <b>typ</b>es; **Lambda compute** <b>f</b>or <b>fa</b>st <b>sma</b>ll <b>bui</b>lds; **privileged mode** <b>f</b>or <b>Doc</b>ker <b>bui</b>lds; **VPC configuration** <b>t</b>o <b>rea</b>ch <b>priv</b>ate <b>resou</b>rces (<b>th</b>en <b>y</b>ou <b>ne</b>ed <b>Netw</b>ork <b>Addr</b>ess <b>Transl</b>ation [NAT] <b>o</b>r <b>endpo</b>ints <b>f</b>or <b>inte</b>rnet/AWS APIs); <b>t</b>he **service role** <b>defi</b>nes <b>wh</b>at <b>t</b>he <b>bui</b>ld <b>m</b>ay <b>d</b>o; <b>bui</b>ld **timeout** (<b>defa</b>ult 60 <b>m</b>in, <b>u</b>p <b>t</b>o 36 <b>h</b>); <b>bat</b>ch <b>bui</b>lds; <b>webh</b>ook <b>trig</b>gers; <b>lo</b>gs <b>t</b>o **CloudWatch Logs/S3**; <b>loc</b>al <b>test</b>ing <b>wi</b>th <b>t</b>he CodeBuild <b>age</b>nt.

**Exam traps**
- "<b>Requ</b>ire <b>mana</b>ger <b>appr</b>oval <b>bef</b>ore <b>produ</b>ction <b>dep</b>loy" → **manual approval action**.
- "<b>Pa</b>ss <b>secr</b>ets <b>t</b>o <b>t</b>he <b>bui</b>ld" → <b>build</b>spec **`env.secrets-manager` / `parameter-store`**.
- "<b>Bui</b>ld <b>nee</b>ds <b>t</b>o <b>rea</b>ch <b>a</b> <b>priv</b>ate <b>Relat</b>ional <b>Data</b>base <b>Serv</b>ice (RDS)" → **CodeBuild VPC config**.
- "<b>Spe</b>ed <b>u</b>p <b>bui</b>lds <b>th</b>at <b>down</b>load <b>depend</b>encies" → **CodeBuild cache**.
- "<b>Dep</b>loy <b>t</b>o <b>pr</b>od <b>acco</b>unt <b>fr</b>om <b>too</b>ls <b>acco</b>unt" → **cross-account roles + KMS key for artifacts**.
- "<b>apps</b>pec <b>v</b>s <b>build</b>spec" → <b>apps</b>pec = CodeDeploy; <b>build</b>spec = CodeBuild.

### Deployment strategies (skill 3.3.6) `[also: DOP]`

**The question every strategy answers.** "<b>H</b>ow <b>d</b>o <b>I</b> <b>repl</b>ace <b>t</b>he <b>runn</b>ing <b>vers</b>ion <b>wi</b>th <b>t</b>he <b>n</b>ew <b>o</b>ne <b>with</b>out <b>hurt</b>ing <b>use</b>rs, <b>a</b>nd <b>h</b>ow <b>fa</b>st <b>c</b>an <b>I</b> <b>un</b>do <b>i</b>t?" <b>T</b>he <b>tra</b>de-<b>o</b>ff <b>i</b>s <b>alw</b>ays **speed and cost** <b>v</b>s **safety and rollback time**.

- **All at once / in place**: <b>repl</b>ace <b>every</b>thing <b>n</b>ow. <b>Fast</b>est <b>a</b>nd <b>chea</b>pest, <b>b</b>ut <b>down</b>time <b>o</b>r <b>fu</b>ll <b>expo</b>sure <b>i</b>f <b>t</b>he <b>n</b>ew <b>vers</b>ion <b>i</b>s <b>b</b>ad; <b>roll</b>back <b>mea</b>ns <b>redepl</b>oying.
- **Rolling**: <b>repl</b>ace <b>a</b> <b>f</b>ew <b>serv</b>ers <b>a</b>t <b>a</b> <b>ti</b>me. <b>N</b>o <b>ext</b>ra <b>serv</b>ers, <b>b</b>ut <b>capa</b>city <b>di</b>ps <b>a</b>nd <b>f</b>or <b>a</b> <b>whi</b>le <b>o</b>ld <b>a</b>nd <b>n</b>ew <b>vers</b>ions <b>r</b>un <b>si</b>de <b>b</b>y <b>si</b>de.
- **Immutable**: <b>nev</b>er <b>mod</b>ify <b>runn</b>ing <b>serv</b>ers; <b>lau</b>nch <b>a</b> <b>fre</b>sh <b>fu</b>ll <b>s</b>et <b>wi</b>th <b>t</b>he <b>n</b>ew <b>vers</b>ion, <b>swi</b>tch, <b>disc</b>ard <b>t</b>he <b>o</b>ld. <b>Sa</b>fe, <b>slo</b>wer, <b>tempor</b>arily <b>dou</b>ble <b>co</b>st.
- **Blue/green**: <b>r</b>un <b>t</b>he <b>o</b>ld (<b>bl</b>ue) <b>a</b>nd <b>n</b>ew (<b>gre</b>en) <b>enviro</b>nments <b>i</b>n <b>para</b>llel, <b>th</b>en **switch all traffic** <b>a</b>t <b>on</b>ce (<b>lo</b>ad <b>bala</b>ncer, DNS, URL <b>sw</b>ap). <b>Inst</b>ant <b>roll</b>back <b>b</b>y <b>switc</b>hing <b>ba</b>ck; <b>tempor</b>arily <b>dou</b>ble <b>co</b>st.
- **Canary**: <b>se</b>nd <b>a</b> **small percentage** (<b>s</b>ay 10%) <b>o</b>f <b>traf</b>fic <b>t</b>o <b>t</b>he <b>n</b>ew <b>vers</b>ion, <b>wat</b>ch <b>ala</b>rms, <b>th</b>en <b>se</b>nd <b>t</b>he <b>re</b>st (<b>o</b>r <b>ro</b>ll <b>ba</b>ck).
- **Linear**: <b>incr</b>ease <b>t</b>he <b>sha</b>re <b>i</b>n <b>equ</b>al <b>ste</b>ps (10% <b>eve</b>ry <b>min</b>ute) <b>unt</b>il 100%.

| <b>Stra</b>tegy | AWS <b>implemen</b>tations |
|---|---|
| **All at once / in place** | CodeDeploy `AllAtOnce`, <b>Beans</b>talk <b>a</b>ll <b>a</b>t <b>on</b>ce, <b>Lam</b>bda `AllAtOnce` |
| **Rolling** | CodeDeploy `HalfAtATime`/`OneAtATime`, ECS <b>roll</b>ing <b>upd</b>ate, EKS <b>Deploy</b>ments, <b>Beans</b>talk <b>roll</b>ing (+ <b>addit</b>ional <b>bat</b>ch), ASG <b>inst</b>ance <b>refr</b>esh |
| **Immutable** | <b>Beans</b>talk <b>immut</b>able (<b>n</b>ew ASG), <b>n</b>ew <b>ta</b>sk <b>se</b>ts/<b>insta</b>nces |
| **Blue/green** | CodeDeploy <b>bl</b>ue/<b>gre</b>en (EC2, ECS), ECS <b>nat</b>ive <b>bl</b>ue/<b>gre</b>en, <b>Beans</b>talk **Canonical Name (CNAME) swap**, <b>Rou</b>te 53/ALB <b>weig</b>hted <b>swi</b>tch, API <b>Gate</b>way <b>sta</b>ges, <b>Lam</b>bda <b>ali</b>as <b>swi</b>tch |
| **Canary** | CodeDeploy `LambdaCanary...`/`ECSCanary...`, API <b>Gate</b>way **stage canary**, <b>Lam</b>bda **weighted alias**, <b>Beans</b>talk **traffic splitting**, AppConfig <b>grad</b>ual <b>roll</b>out, CloudFront <b>conti</b>nuous <b>deplo</b>yment |
| **Linear** | CodeDeploy `...Linear...`, AppConfig <b>lin</b>ear <b>stra</b>tegy |

**AWS Elastic Beanstalk** <b>i</b>s <b>a</b> <b>plat</b>form <b>th</b>at <b>depl</b>oys <b>a</b>nd <b>ru</b>ns <b>yo</b>ur <b>w</b>eb <b>a</b>pp (<b>i</b>t <b>crea</b>tes <b>t</b>he EC2, <b>lo</b>ad <b>bala</b>ncer <b>a</b>nd <b>scal</b>ing <b>f</b>or <b>y</b>ou). <b>I</b>ts **deployment policies**:
- **All at once**: <b>fast</b>est, <b>cau</b>ses <b>down</b>time.
- **Rolling**: <b>batc</b>hes; <b>redu</b>ced <b>capa</b>city <b>dur</b>ing <b>dep</b>loy.
- **Rolling with additional batch**: <b>laun</b>ches <b>a</b>n <b>ext</b>ra <b>bat</b>ch <b>fir</b>st, <b>s</b>o **full capacity** <b>i</b>s <b>ke</b>pt.
- **Immutable**: <b>n</b>ew <b>insta</b>nces <b>i</b>n <b>a</b> <b>tempo</b>rary ASG; <b>saf</b>est, <b>a</b>nd <b>roll</b>back <b>i</b>s <b>ju</b>st <b>termin</b>ating <b>t</b>he <b>n</b>ew <b>insta</b>nces.
- **Traffic splitting**: <b>can</b>ary <b>t</b>o <b>n</b>ew <b>insta</b>nces <b>f</b>or <b>a</b>n <b>evalu</b>ation <b>per</b>iod.
- **Blue/green**: <b>clo</b>ne <b>t</b>he <b>enviro</b>nment, <b>th</b>en **swap environment URLs (CNAME)**.
- <b>Configu</b>ration <b>v</b>ia `.ebextensions/*.config`, `.platform` <b>hoo</b>ks, `Procfile`, <b>sav</b>ed <b>configu</b>rations; **worker environments** <b>re</b>ad <b>fr</b>om SQS (`cron.yaml` <b>f</b>or <b>peri</b>odic <b>tas</b>ks); EB CLI (`eb init`, `eb create`, `eb deploy`, `eb swap`).

**Exam traps**
- "<b>Beans</b>talk <b>dep</b>loy <b>wi</b>th <b>ze</b>ro <b>down</b>time <b>a</b>nd <b>fu</b>ll <b>capa</b>city, <b>chea</b>pest" → **rolling with additional batch**.
- "<b>Saf</b>est <b>Beans</b>talk <b>dep</b>loy <b>wi</b>th <b>fast</b>est <b>roll</b>back" → **immutable** (<b>o</b>r <b>bl</b>ue/<b>gre</b>en <b>sw</b>ap).
- "<b>Te</b>st <b>a</b> <b>n</b>ew <b>Beans</b>talk <b>vers</b>ion <b>o</b>n 10% <b>traf</b>fic" → **traffic splitting**.
- "<b>Inst</b>ant <b>swi</b>tch <b>ba</b>ck <b>t</b>o <b>o</b>ld <b>vers</b>ion" → **blue/green**.

### Rollback (skill 3.3.7) `[also: DOP]`

**What it is.** **Rollback** <b>i</b>s <b>retur</b>ning <b>t</b>o <b>t</b>he <b>la</b>st <b>kno</b>wn <b>go</b>od <b>vers</b>ion <b>aft</b>er <b>a</b> <b>b</b>ad <b>rele</b>ase. <b>I</b>t <b>c</b>an <b>b</b>e **automatic** (<b>trigg</b>ered <b>b</b>y <b>a</b> <b>fail</b>ure <b>o</b>r <b>a</b>n <b>ala</b>rm) <b>o</b>r **manual**. <b>Eve</b>ry <b>serv</b>ice <b>h</b>as <b>i</b>ts <b>o</b>wn <b>mecha</b>nism:

- **CloudFormation**: <b>autom</b>atic <b>roll</b>back <b>o</b>n <b>sta</b>ck <b>cre</b>ate/<b>upd</b>ate <b>fail</b>ure; **rollback triggers** (CloudWatch <b>ala</b>rms <b>watc</b>hed <b>dur</b>ing <b>t</b>he <b>upd</b>ate <b>a</b>nd <b>f</b>or <b>u</b>p <b>t</b>o 180 <b>m</b>in <b>aft</b>er); `--disable-rollback` <b>kee</b>ps <b>fai</b>led <b>resou</b>rces <b>f</b>or <b>debug</b>ging; <b>a</b> <b>sta</b>ck <b>stu</b>ck <b>i</b>n `UPDATE_ROLLBACK_FAILED` <b>i</b>s <b>fix</b>ed <b>wi</b>th `continue-update-rollback` (<b>optio</b>nally <b>skip</b>ping <b>resou</b>rces); <b>man</b>ual <b>roll</b>back = <b>rede</b>ploy <b>t</b>he <b>prev</b>ious <b>temp</b>late/<b>param</b>eters.
- **CodeDeploy**: **automatic rollback** <b>wh</b>en <b>a</b> <b>deplo</b>yment <b>fai</b>ls <b>o</b>r <b>wh</b>en **CloudWatch alarms** <b>ent</b>er ALARM (<b>confi</b>gured <b>o</b>n <b>t</b>he <b>deplo</b>yment <b>gro</b>up); <b>man</b>ual <b>roll</b>back = <b>rede</b>ploy <b>t</b>he <b>la</b>st <b>go</b>od <b>revi</b>sion (CodeDeploy <b>crea</b>tes <b>a</b> **new** <b>deplo</b>yment <b>o</b>f <b>t</b>he <b>o</b>ld <b>revi</b>sion); `stop-deployment --auto-rollback-enabled`.
- **Lambda**: <b>poi</b>nt <b>t</b>he <b>ali</b>as <b>ba</b>ck <b>t</b>o <b>t</b>he <b>prev</b>ious <b>vers</b>ion (<b>inst</b>ant); SAM `DeploymentPreference` <b>rol</b>ls <b>ba</b>ck <b>o</b>n <b>ala</b>rms <b>o</b>r <b>ho</b>ok <b>fail</b>ures.
- **ECS**: <b>circ</b>uit <b>brea</b>ker <b>roll</b>back; <b>rede</b>ploy <b>t</b>he <b>prev</b>ious <b>ta</b>sk <b>defin</b>ition <b>revi</b>sion; CodeDeploy <b>bl</b>ue/<b>gre</b>en <b>rero</b>utes <b>t</b>o <b>t</b>he <b>orig</b>inal <b>ta</b>sk <b>s</b>et.
- **CodePipeline**: **stage rollback** <b>t</b>o <b>t</b>he <b>la</b>st <b>succe</b>ssful <b>execu</b>tion's <b>artif</b>acts; <b>ret</b>ry <b>fai</b>led <b>acti</b>ons.
- **API Gateway**: <b>rede</b>ploy <b>a</b> <b>prev</b>ious <b>deplo</b>yment <b>t</b>o <b>t</b>he <b>sta</b>ge (<b>deplo</b>yment <b>hist</b>ory) <b>o</b>r <b>ro</b>ll <b>ba</b>ck <b>t</b>he <b>can</b>ary.
- **Beanstalk**: <b>dep</b>loy <b>a</b> <b>prev</b>ious <b>applic</b>ation <b>vers</b>ion; <b>sw</b>ap CNAMEs <b>ba</b>ck; <b>f</b>or <b>immut</b>able, <b>termi</b>nate <b>t</b>he <b>n</b>ew <b>insta</b>nces.
- **AppConfig**: <b>autom</b>atic <b>roll</b>back <b>o</b>n <b>ala</b>rm <b>dur</b>ing <b>deplo</b>yment.

**Exam traps**
- "<b>Automat</b>ically <b>ro</b>ll <b>ba</b>ck <b>wh</b>en <b>t</b>he <b>err</b>or-<b>ra</b>te <b>ala</b>rm <b>fir</b>es <b>aft</b>er <b>dep</b>loy" → **CodeDeploy/SAM alarms** <b>o</b>r CloudFormation <b>roll</b>back <b>trig</b>gers.
- "<b>Insta</b>ntly <b>rev</b>ert <b>a</b> <b>b</b>ad <b>Lam</b>bda <b>rele</b>ase" → **point the alias to the previous version**.

### Source control for versions and releases (skill 3.3.8) `[also: DOP]`

**What it is.** <b>G</b>it <b>hist</b>ory <b>giv</b>es <b>eve</b>ry <b>rele</b>ase <b>a</b> <b>na</b>me <b>a</b>nd <b>a</b> <b>trace</b>able <b>ori</b>gin.

- **Branches**: `main`/<b>tru</b>nk (<b>alw</b>ays <b>deplo</b>yable), <b>feat</b>ure <b>bran</b>ches, <b>rele</b>ase <b>bran</b>ches, <b>hot</b>fix <b>bran</b>ches; **branch protection** (<b>requ</b>ired <b>revi</b>ews <b>a</b>nd <b>sta</b>tus <b>che</b>cks).
- **Tags/labels**: <b>annot</b>ated <b>G</b>it <b>ta</b>gs <b>ma</b>rk <b>rele</b>ases (`v2.3.0`, <b>sema</b>ntic <b>versi</b>oning: MAJOR.MINOR.PATCH) <b>a</b>nd <b>c</b>an <b>trig</b>ger <b>rele</b>ase <b>pipel</b>ines (CodePipeline V2 <b>t</b>ag <b>trig</b>gers). <b>Conta</b>iner <b>ima</b>ge <b>ta</b>gs <b>a</b>nd <b>Lam</b>bda **version descriptions** <b>li</b>nk <b>deploy</b>ments <b>t</b>o <b>comm</b>its; GitHub <b>rele</b>ases/<b>chang</b>elogs.
- **Merging**: <b>pu</b>ll <b>requ</b>ests <b>wi</b>th CI <b>che</b>cks; <b>squ</b>ash/<b>mer</b>ge <b>comm</b>its; **revert commits** <b>a</b>s <b>t</b>he <b>roll</b>back <b>to</b>ol <b>i</b>n GitOps (<b>whe</b>re <b>G</b>it <b>i</b>s <b>t</b>he <b>sou</b>rce <b>o</b>f <b>tru</b>th <b>f</b>or <b>wh</b>at <b>ru</b>ns).
- **Traceability**: <b>pa</b>ss <b>t</b>he <b>com</b>mit SHA <b>thro</b>ugh <b>t</b>he <b>pipe</b>line (CodePipeline <b>varia</b>bles `#{SourceVariables.CommitId}`) <b>in</b>to <b>ima</b>ge <b>ta</b>gs, <b>Lam</b>bda <b>vers</b>ion <b>descri</b>ptions, CloudFormation <b>param</b>eters <b>a</b>nd AppConfig <b>vers</b>ions.

**Exam traps**
- "<b>On</b>ly <b>dep</b>loy <b>t</b>o <b>produ</b>ction <b>wh</b>en <b>a</b> <b>rele</b>ase <b>t</b>ag <b>i</b>s <b>pus</b>hed" → **pipeline trigger on Git tags**.
- "<b>Iden</b>tify <b>whi</b>ch <b>com</b>mit <b>i</b>s <b>runn</b>ing <b>i</b>n <b>pr</b>od" → <b>t</b>ag <b>artif</b>acts <b>wi</b>th <b>t</b>he **commit SHA**.

### AI tools in CI/CD (skill 3.3.9)

**What it is.** AI <b>c</b>an <b>ta</b>ke <b>ov</b>er <b>judg</b>ment-<b>hea</b>vy <b>cho</b>res <b>aro</b>und <b>a</b> <b>pipe</b>line, <b>wi</b>th <b>hum</b>ans <b>sti</b>ll <b>appro</b>ving <b>ris</b>ky <b>ste</b>ps.

- **Uses**: **automated deployment approvals** (AI <b>revi</b>ews <b>cha</b>nge <b>se</b>ts/<b>dif</b>fs, <b>te</b>st <b>resu</b>lts <b>a</b>nd <b>ri</b>sk, <b>th</b>en <b>recom</b>mends <b>o</b>r <b>gat</b>es <b>appr</b>oval; <b>hum</b>ans <b>st</b>ay <b>i</b>n <b>t</b>he <b>lo</b>op <b>f</b>or <b>produ</b>ction), **environment provisioning** (<b>gene</b>rate IaC <b>fr</b>om <b>natu</b>ral <b>lang</b>uage/<b>spe</b>cs; <b>sp</b>in <b>u</b>p <b>ephem</b>eral <b>te</b>st <b>enviro</b>nments), **post-deployment validation** (<b>anal</b>yze <b>metr</b>ics, <b>lo</b>gs <b>a</b>nd <b>tra</b>ces <b>aft</b>er <b>rele</b>ase, <b>det</b>ect <b>anoma</b>lies, <b>recom</b>mend <b>roll</b>back), <b>autom</b>ated <b>co</b>de <b>rev</b>iew <b>o</b>n <b>pu</b>ll <b>requ</b>ests, <b>rele</b>ase-<b>not</b>es <b>gener</b>ation, <b>pipe</b>line <b>fail</b>ure <b>anal</b>ysis.
- **AWS tools**: **Kiro** (<b>head</b>less <b>mo</b>de <b>i</b>n CI <b>t</b>o <b>r</b>un <b>age</b>nt <b>tas</b>ks <b>su</b>ch <b>a</b>s <b>gener</b>ating IaC, <b>fix</b>ing <b>bui</b>lds <b>o</b>r <b>writ</b>ing <b>tes</b>ts; <b>hoo</b>ks; MCP <b>integr</b>ations <b>wi</b>th AWS <b>serv</b>ices), **AWS DevOps Agent** (<b>rele</b>ase <b>manag</b>ement: <b>rele</b>ase-<b>readi</b>ness <b>revi</b>ews <b>o</b>f <b>co</b>de <b>chan</b>ges, <b>depen</b>dency <b>mapp</b>ing <b>acr</b>oss <b>rep</b>os, <b>auton</b>omous <b>rele</b>ase <b>test</b>ing; <b>produ</b>ction <b>inci</b>dent <b>investi</b>gation <b>a</b>nd <b>roll</b>back <b>recommen</b>dations), **Amazon Bedrock** <b>cal</b>led <b>fr</b>om CodeBuild/<b>Lam</b>bda/<b>St</b>ep <b>Funct</b>ions <b>t</b>o <b>summa</b>rize <b>dif</b>fs <b>o</b>r <b>anal</b>yze <b>te</b>st <b>out</b>put, <b>a</b>nd **CloudWatch** <b>anom</b>aly <b>detec</b>tion <b>a</b>nd AI-<b>assi</b>sted <b>investi</b>gations <b>f</b>or <b>po</b>st-<b>dep</b>loy <b>che</b>cks.
- **Pattern**: CodePipeline → <b>a</b> CodeBuild <b>st</b>ep <b>invo</b>kes <b>a</b>n AI <b>rev</b>iew (<b>Bedr</b>ock/<b>Ki</b>ro <b>head</b>less) → <b>wri</b>tes <b>a</b> <b>rep</b>ort/<b>sco</b>re → **manual approval** <b>act</b>ion (<b>o</b>r <b>a</b>n <b>autom</b>ated <b>ga</b>te <b>o</b>n <b>t</b>he <b>sco</b>re) → <b>dep</b>loy <b>wi</b>th **CodeDeploy canary + CloudWatch alarm rollback** → <b>po</b>st-<b>deplo</b>yment <b>valid</b>ation <b>st</b>ep.

**Exam traps**
- "<b>U</b>se AI <b>t</b>o <b>rev</b>iew <b>ea</b>ch <b>cha</b>nge <b>s</b>et <b>a</b>nd <b>summa</b>rize <b>ri</b>sk <b>bef</b>ore <b>appr</b>oval" → **AI step (Bedrock/Kiro) + manual approval**.
- "<b>Automat</b>ically <b>vali</b>date <b>aft</b>er <b>deplo</b>yment <b>a</b>nd <b>ro</b>ll <b>ba</b>ck <b>o</b>n <b>anoma</b>lies" → **post-deploy validation + alarm-based rollback**.

---

## Gotchas and exam traps

- **Build once, deploy many**: <b>extern</b>alize <b>enviro</b>nment <b>con</b>fig (AppConfig, <b>Param</b>eter <b>Sto</b>re, <b>sta</b>ge <b>varia</b>bles).
- <b>Nat</b>ive <b>Pyt</b>hon/<b>No</b>de <b>depend</b>encies <b>mu</b>st <b>mat</b>ch **Lambda OS/arch** (`sam build --use-container`).
- ECR **tag immutability** <b>prev</b>ents <b>overw</b>rites; **lifecycle policies** <b>exp</b>ire <b>ima</b>ges; CodeBuild <b>Doc</b>ker <b>bui</b>lds <b>ne</b>ed **privileged mode**.
- API <b>Gate</b>way REST <b>chan</b>ges <b>ne</b>ed <b>a</b> **deployment to a stage**; <b>sta</b>ge URL <b>incl</b>udes <b>t</b>he <b>sta</b>ge <b>na</b>me.
- <b>Sta</b>ge <b>varia</b>bles <b>poin</b>ting <b>t</b>o <b>Lam</b>bda <b>alia</b>ses <b>ne</b>ed **Lambda permissions per alias**.
- **`sam local invoke`** + `sam local generate-event` <b>f</b>or <b>loc</b>al <b>tes</b>ts; CDK **assertions/snapshots** <b>f</b>or IaC <b>tes</b>ts.
- **Mock integration** = API <b>with</b>out <b>back</b>end.
- <b>Lam</b>bda <b>z</b>ip **50 MB / 250 MB**, <b>ima</b>ge **10 GB**, **5 layers**.
- ECS <b>roll</b>ing: `minimumHealthyPercent`/`maximumPercent`; **circuit breaker** <b>roll</b>back; <b>n</b>ew <b>ima</b>ge = <b>n</b>ew **task definition revision**.
- **appspec.yml** (CodeDeploy) <b>v</b>s **buildspec.yml** (CodeBuild); <b>hoo</b>ks <b>ord</b>er ApplicationStop → BeforeInstall → AfterInstall → ApplicationStart → ValidateService.
- CodeDeploy EC2 <b>nee</b>ds <b>t</b>he **agent** + <b>inst</b>ance <b>prof</b>ile S3 <b>acc</b>ess.
- SAM <b>grad</b>ual <b>depl</b>oys: **AutoPublishAlias + DeploymentPreference**.
- <b>Beans</b>talk: <b>immut</b>able = <b>saf</b>est; <b>roll</b>ing <b>wi</b>th <b>addit</b>ional <b>bat</b>ch = <b>fu</b>ll <b>capa</b>city; <b>bl</b>ue/<b>gre</b>en = **CNAME swap**.
- CodePipeline <b>cro</b>ss-<b>acco</b>unt <b>nee</b>ds **customer managed KMS key** <b>f</b>or <b>artif</b>acts + <b>rol</b>es.

## Quick-recall summary

- **Artifacts**: <b>depend</b>encies, <b>lay</b>ers, CodeArtifact, <b>Docker</b>files, ECR (<b>ta</b>gs, <b>immuta</b>bility, <b>lifec</b>ycle, <b>scan</b>ning), <b>rep</b>os <b>v</b>ia CodeConnections, AppConfig/<b>Param</b>eter <b>Sto</b>re/<b>Secr</b>ets <b>Mana</b>ger/<b>sta</b>ge <b>varia</b>bles, API <b>Gate</b>way <b>sta</b>ges/<b>endpo</b>ints/<b>cus</b>tom <b>doma</b>ins.
- **Testing**: SAM CLI (<b>bui</b>ld, <b>loc</b>al <b>inv</b>oke/<b>sta</b>rt-<b>a</b>pi, <b>gene</b>rate-<b>eve</b>nt, <b>sy</b>nc, <b>rem</b>ote <b>inv</b>oke), CDK <b>asser</b>tions <b>a</b>nd <b>snaps</b>hots, <b>c</b>fn-<b>li</b>nt/<b>Gua</b>rd, API <b>Gate</b>way <b>moc</b>ks, <b>te</b>st <b>eve</b>nts, <b>enviro</b>nments (<b>alia</b>ses, <b>ima</b>ge <b>ta</b>gs, <b>Ampl</b>ify <b>bran</b>ches/<b>prev</b>iews, <b>Copi</b>lot <b>enviro</b>nments, <b>sta</b>ges), AI-<b>gener</b>ated <b>tes</b>ts.
- **Deploying**: <b>Lam</b>bda <b>packa</b>ging, ECS/EKS/<b>Farg</b>ate <b>deploy</b>ments, CloudFormation/SAM (AutoPublishAlias, DeploymentPreference), CodeDeploy (<b>apps</b>pec, <b>hoo</b>ks, <b>conf</b>igs), CodePipeline V2 (<b>trig</b>gers, <b>appro</b>vals, <b>cro</b>ss-<b>acco</b>unt) + CodeBuild (<b>build</b>spec, <b>e</b>nv <b>secr</b>ets, VPC, <b>cac</b>he, <b>repo</b>rts), <b>strat</b>egies, <b>roll</b>back <b>every</b>where, <b>G</b>it <b>ta</b>gs/<b>bran</b>ches, AI <b>i</b>n CI/CD.
