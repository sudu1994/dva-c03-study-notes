# Domain 2: Security (26%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined <b>a</b>nd <b>assu</b>mes <b>n</b>o <b>earl</b>ier AWS <b>knowl</b>edge. <b>Eve</b>ry <b>conc</b>ept (<b>iden</b>tity, <b>tok</b>ens, <b>rol</b>es, <b>encry</b>ption, <b>secr</b>ets) <b>i</b>s <b>expla</b>ined <b>fr</b>om <b>ze</b>ro <b>bef</b>ore <b>t</b>he <b>ex</b>am <b>deta</b>ils. <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>al</b>so <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 13 of the 50 scored questions.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>authen</b>ticate <b>use</b>rs <b>a</b>nd <b>serv</b>ices, <b>autho</b>rize <b>th</b>em <b>corre</b>ctly, <b>ca</b>ll <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices (AWS) <b>secu</b>rely <b>fr</b>om <b>co</b>de, <b>prot</b>ect <b>da</b>ta <b>wi</b>th <b>encry</b>ption, <b>certif</b>icates <b>a</b>nd <b>secr</b>ets, <b>han</b>dle <b>sensi</b>tive <b>da</b>ta, <b>a</b>nd (<b>n</b>ew <b>i</b>n C03) <b>u</b>se <b>Artif</b>icial <b>Intell</b>igence (AI) <b>serv</b>ices <b>saf</b>ely.
>
> <b>Ta</b>gs <b>li</b>ke `[also: DOP]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t <b>i</b>s <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>tas</b>ks <b>a</b>nd <b>ski</b>lls](#exam-tasks-and-skills)
- [<b>Ta</b>sk 2.1: <b>Authent</b>ication <b>a</b>nd <b>authori</b>zation](#task-21-authentication-and-authorization)
- [<b>Ta</b>sk 2.2: <b>Encry</b>ption <b>a</b>nd <b>sensi</b>tive <b>da</b>ta](#task-22-encryption-and-sensitive-data)
- [<b>Ta</b>sk 2.3: AI <b>serv</b>ice <b>secu</b>rity <b>ris</b>ks](#task-23-ai-service-security-risks)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam tasks and skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial DVA-C03 <b>ex</b>am <b>gui</b>de. <b>Exa</b>ct <b>word</b>ing: https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html

### Task 2.1: Implement authentication and authorization for applications and AWS services
- **2.1.1** <b>Imple</b>ment <b>iden</b>tity <b>feder</b>ation.
- **2.1.2** <b>Imple</b>ment <b>acc</b>ess <b>cont</b>rol (<b>fi</b>ne-<b>grai</b>ned <b>permis</b>sions, <b>secu</b>rity <b>tok</b>ens, <b>Mul</b>ti-<b>Fac</b>tor <b>Authent</b>ication [MFA]).
- **2.1.3** <b>Confi</b>gure <b>progra</b>mmatic <b>acc</b>ess <b>t</b>o AWS.
- **2.1.4** <b>U</b>se <b>presi</b>gned URLs <b>f</b>or <b>ti</b>me-<b>limi</b>ted <b>acc</b>ess (<b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice [S3], CloudFront).
- **2.1.5** <b>Ma</b>ke <b>authent</b>icated <b>cal</b>ls <b>t</b>o AWS <b>serv</b>ices.
- **2.1.6** <b>Def</b>ine <b>permis</b>sions <b>f</b>or <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement (IAM) <b>princ</b>ipals (<b>use</b>rs, <b>rol</b>es, <b>serv</b>ices) <b>a</b>nd <b>resou</b>rces.
- **2.1.7** <b>Ass</b>ume <b>a</b>n IAM <b>ro</b>le.

### Task 2.2: Implement encryption and manage sensitive data
- **2.2.1** <b>App</b>ly <b>encry</b>ption <b>a</b>t <b>re</b>st <b>a</b>nd <b>i</b>n <b>tran</b>sit.
- **2.2.2** <b>Man</b>age <b>certif</b>icates (AWS <b>Certif</b>icate <b>Mana</b>ger [ACM], AWS <b>Priv</b>ate <b>Certif</b>icate <b>Autho</b>rity [CA]).
- **2.2.3** <b>Sel</b>ect <b>a</b>nd <b>app</b>ly <b>cli</b>ent-<b>si</b>de <b>o</b>r <b>ser</b>ver-<b>si</b>de <b>encry</b>ption.
- **2.2.4** <b>U</b>se <b>encry</b>ption <b>ke</b>ys <b>t</b>o <b>encr</b>ypt <b>a</b>nd <b>decr</b>ypt <b>da</b>ta.
- **2.2.5** <b>Gene</b>rate <b>certif</b>icates <b>a</b>nd <b>Sec</b>ure <b>She</b>ll (SSH) <b>ke</b>ys <b>f</b>or <b>develo</b>pment.
- **2.2.6** <b>Iden</b>tify, <b>ma</b>sk <b>a</b>nd <b>lim</b>it <b>acc</b>ess <b>t</b>o <b>sensi</b>tive <b>da</b>ta (<b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation [PII], <b>Prote</b>cted <b>Hea</b>lth <b>Inform</b>ation [PHI]).
- **2.2.7** <b>U</b>se <b>sec</b>ret <b>manag</b>ement <b>serv</b>ices.

### Task 2.3: Identify and mitigate security risks of using AI services (new in C03)
- **2.3.1** <b>Requ</b>est <b>a</b>nd <b>man</b>age <b>acc</b>ess <b>t</b>o AI <b>serv</b>ices.
- **2.3.2** <b>U</b>se <b>da</b>ta <b>priv</b>acy <b>cont</b>rols <b>wh</b>en <b>send</b>ing <b>da</b>ta <b>t</b>o AI <b>serv</b>ices (<b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud [VPC] <b>endpo</b>ints <b>f</b>or <b>priv</b>ate <b>connec</b>tivity; <b>inp</b>uts/<b>outp</b>uts <b>n</b>ot <b>us</b>ed <b>t</b>o <b>tra</b>in <b>mod</b>els).
- **2.3.3** <b>Fil</b>ter <b>a</b>nd <b>cont</b>rol <b>mod</b>el <b>inp</b>uts <b>a</b>nd <b>outp</b>uts (<b>cont</b>ent <b>filte</b>ring, <b>sensi</b>tive <b>inform</b>ation <b>detec</b>tion, PII/PHI <b>redac</b>tion, <b>den</b>ied <b>top</b>ics, <b>pro</b>mpt <b>injec</b>tion <b>prote</b>ction).
- **2.3.4** <b>Sec</b>ure AI <b>age</b>nt <b>intera</b>ctions (<b>to</b>ol-<b>u</b>se <b>authori</b>zation, <b>sess</b>ion <b>isola</b>tion, <b>hum</b>an-<b>i</b>n-<b>t</b>he-<b>lo</b>op <b>appro</b>vals).
- **2.3.5** <b>Prot</b>ect <b>sensi</b>tive <b>cont</b>ent <b>i</b>n <b>monit</b>oring <b>lo</b>gs <b>fr</b>om AI <b>intera</b>ctions.

---

## Task 2.1: Authentication and authorization

**Two words to keep apart.** **Authentication** (authN) <b>answ</b>ers "**who are you?**" (<b>prov</b>ing <b>iden</b>tity <b>wi</b>th <b>a</b> <b>pass</b>word, <b>a</b> <b>tok</b>en, <b>a</b> <b>certif</b>icate). **Authorization** (authZ) <b>answ</b>ers "**what are you allowed to do?**" (<b>permis</b>sions). <b>Alm</b>ost <b>eve</b>ry <b>ques</b>tion <b>i</b>n <b>th</b>is <b>ta</b>sk <b>i</b>s <b>o</b>ne <b>o</b>f <b>tho</b>se <b>t</b>wo, <b>o</b>r <b>t</b>he <b>plum</b>bing <b>th</b>at <b>conn</b>ects <b>th</b>em.

### Amazon Cognito and identity federation (skill 2.1.1) `[also: SAA]`

**The problem.** <b>Yo</b>ur <b>w</b>eb <b>o</b>r <b>mob</b>ile <b>a</b>pp <b>nee</b>ds <b>si</b>gn-<b>u</b>p, <b>si</b>gn-<b>i</b>n, <b>pass</b>word <b>res</b>et <b>a</b>nd "<b>Si</b>gn <b>i</b>n <b>wi</b>th <b>Goo</b>gle", <b>a</b>nd <b>so</b>me <b>use</b>rs <b>ne</b>ed <b>t</b>o <b>tou</b>ch AWS <b>resou</b>rces (<b>li</b>ke <b>the</b>ir <b>o</b>wn S3 <b>fol</b>der). <b>Buil</b>ding <b>th</b>at <b>saf</b>ely <b>your</b>self <b>i</b>s <b>ha</b>rd. **Amazon Cognito** <b>i</b>s <b>t</b>he <b>mana</b>ged <b>serv</b>ice <b>f</b>or <b>i</b>t. <b>I</b>t <b>h</b>as <b>t</b>wo <b>sepa</b>rate <b>par</b>ts <b>th</b>at <b>peo</b>ple <b>const</b>antly <b>conf</b>use:

- **User pools** = <b>a</b> **user directory + login service** (<b>authent</b>ication). <b>Th</b>ey <b>ans</b>wer "<b>w</b>ho <b>i</b>s <b>th</b>is <b>us</b>er?" <b>a</b>nd <b>ha</b>nd <b>yo</b>ur <b>a</b>pp **tokens**.
- **Identity pools** (<b>feder</b>ated <b>ident</b>ities) = <b>a</b> **credential vending machine** (<b>authori</b>zation <b>t</b>o AWS). <b>Th</b>ey <b>sw</b>ap <b>a</b> <b>pro</b>of <b>o</b>f <b>iden</b>tity <b>f</b>or **temporary AWS credentials**.

<b>Typi</b>cal <b>fl</b>ow: <b>us</b>er <b>sig</b>ns <b>i</b>n <b>t</b>o <b>a</b> <b>us</b>er <b>po</b>ol → <b>ge</b>ts <b>tok</b>ens → (<b>optio</b>nally) <b>han</b>ds <b>a</b> <b>tok</b>en <b>t</b>o <b>a</b>n <b>iden</b>tity <b>po</b>ol → <b>ge</b>ts <b>tempo</b>rary AWS <b>creden</b>tials <b>t</b>o <b>ca</b>ll S3/DynamoDB <b>dire</b>ctly.

**Federation in one paragraph.** **Federation** <b>mea</b>ns <b>trus</b>ting <b>anot</b>her <b>sys</b>tem's <b>log</b>in <b>inst</b>ead <b>o</b>f <b>mak</b>ing <b>yo</b>ur <b>o</b>wn <b>passw</b>ords: "<b>Si</b>gn <b>i</b>n <b>wi</b>th <b>Goo</b>gle", <b>o</b>r <b>a</b> <b>comp</b>any's <b>Act</b>ive <b>Direc</b>tory. <b>T</b>he <b>outs</b>ide <b>sys</b>tem <b>i</b>s <b>t</b>he **Identity Provider (IdP)**; <b>i</b>t <b>pro</b>ves <b>w</b>ho <b>t</b>he <b>us</b>er <b>i</b>s, <b>a</b>nd <b>yo</b>ur <b>si</b>de <b>acce</b>pts <b>th</b>at <b>pro</b>of. <b>T</b>he <b>com</b>mon <b>proto</b>cols <b>a</b>re **Security Assertion Markup Language (SAML) 2.0** (<b>enter</b>prise XML-<b>bas</b>ed <b>sin</b>gle <b>si</b>gn-<b>o</b>n), **OpenID Connect (OIDC)** (<b>mod</b>ern <b>iden</b>tity <b>lay</b>er <b>o</b>n <b>t</b>op <b>o</b>f OAuth), <b>a</b>nd **OAuth 2.0** (<b>a</b> <b>frame</b>work <b>f</b>or <b>deleg</b>ated <b>acc</b>ess <b>v</b>ia <b>tok</b>ens). <b>A</b> **JSON Web Token (JWT)** <b>i</b>s <b>t</b>he <b>usu</b>al <b>tok</b>en <b>for</b>mat: <b>a</b> <b>sig</b>ned, base64 <b>te</b>xt <b>bl</b>ob <b>conta</b>ining **claims** (<b>fac</b>ts <b>su</b>ch <b>a</b>s <b>us</b>er ID <b>a</b>nd <b>ema</b>il) <b>th</b>at <b>any</b>one <b>c</b>an <b>ver</b>ify <b>usi</b>ng <b>t</b>he <b>iss</b>uer's <b>pub</b>lic <b>k</b>ey.

**User pools in detail.**
- <b>Feat</b>ures: <b>si</b>gn-<b>u</b>p/<b>si</b>gn-<b>i</b>n, <b>pass</b>word <b>poli</b>cies, **MFA** (<b>Ti</b>me-<b>bas</b>ed <b>O</b>ne-<b>Ti</b>me <b>Pass</b>word [TOTP] <b>ap</b>ps, SMS, <b>ema</b>il), <b>acco</b>unt <b>reco</b>very, <b>ema</b>il/<b>pho</b>ne <b>verifi</b>cation, <b>a</b>nd **advanced security / threat protection** (<b>compro</b>mised-<b>crede</b>ntial <b>detec</b>tion, <b>adap</b>tive <b>authent</b>ication).
- **Federation**: <b>soc</b>ial IdPs (<b>Goo</b>gle, <b>Face</b>book, <b>App</b>le, <b>Ama</b>zon), SAML 2.0 <b>a</b>nd OIDC <b>enter</b>prise IdPs. <b>Feder</b>ated <b>use</b>rs <b>sti</b>ll <b>e</b>nd <b>u</b>p <b>wi</b>th **user pool tokens**, <b>s</b>o <b>yo</b>ur <b>a</b>pp <b>dea</b>ls <b>wi</b>th <b>o</b>ne <b>tok</b>en <b>for</b>mat.
- **Managed login / hosted User Interface (UI)**: <b>a</b> <b>rea</b>dy-<b>ma</b>de <b>si</b>gn-<b>i</b>n <b>pa</b>ge <b>wi</b>th <b>Op</b>en <b>Authori</b>zation (OAuth) 2.0 <b>endpo</b>ints (`/oauth2/authorize`, `/oauth2/token`, `/oauth2/userInfo`).
- **App clients** <b>repre</b>sent <b>yo</b>ur <b>a</b>pp: <b>a</b> <b>cli</b>ent ID, <b>a</b>n <b>opti</b>onal <b>sec</b>ret (<b>f</b>or <b>confid</b>ential/<b>ser</b>ver-<b>si</b>de <b>clie</b>nts) <b>a</b>nd <b>t</b>he <b>allo</b>wed OAuth <b>flo</b>ws. **Authorization code with Proof Key for Code Exchange (PKCE)** <b>i</b>s <b>recomm</b>ended <b>f</b>or <b>w</b>eb/<b>mob</b>ile (<b>t</b>he <b>a</b>pp <b>ge</b>ts <b>a</b> <b>sho</b>rt-<b>liv</b>ed <b>co</b>de, <b>th</b>en <b>tra</b>des <b>i</b>t <b>pl</b>us <b>a</b> <b>o</b>ne-<b>ti</b>me <b>sec</b>ret <b>f</b>or <b>tok</b>ens). **Client credentials** <b>i</b>s <b>f</b>or <b>mach</b>ine-<b>t</b>o-<b>mach</b>ine <b>cal</b>ls, <b>usi</b>ng **resource servers and custom scopes**. <b>Y</b>ou <b>al</b>so <b>regi</b>ster <b>call</b>back URLs.
- **Tokens (all JWTs)**:
  - **ID token**: <b>w</b>ho <b>t</b>he <b>us</b>er <b>i</b>s (<b>cla</b>ims <b>li</b>ke `sub`, `email`, `cognito:groups`).
  - **Access token**: <b>wh</b>at <b>t</b>he <b>us</b>er <b>m</b>ay <b>d</b>o, <b>conta</b>ining <b>sco</b>pes; <b>prese</b>nted <b>t</b>o <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>faces (APIs).
  - **Refresh token**: <b>tra</b>des <b>f</b>or <b>n</b>ew ID/<b>acc</b>ess <b>tok</b>ens <b>with</b>out <b>sign</b>ing <b>i</b>n <b>aga</b>in; <b>defa</b>ult 30 <b>da</b>ys, <b>config</b>urable.
  - ID <b>a</b>nd <b>acc</b>ess <b>tok</b>ens <b>la</b>st **1 hour** <b>b</b>y <b>defa</b>ult (<b>config</b>urable 5 <b>m</b>in–1 <b>d</b>ay).
  - **Validating a token** <b>i</b>n <b>yo</b>ur <b>back</b>end: <b>ver</b>ify <b>t</b>he <b>signa</b>ture <b>usi</b>ng <b>t</b>he <b>po</b>ol's **JSON Web Key Set (JWKS)** <b>publi</b>shed <b>a</b>t `/.well-known/jwks.json`, <b>th</b>en <b>che</b>ck `iss` (<b>iss</b>uer), `aud`/`client_id`, `token_use`, <b>a</b>nd `exp` (<b>n</b>ot <b>expi</b>red).
- **Groups** (<b>optio</b>nally <b>map</b>ped <b>t</b>o <b>a</b>n IAM <b>ro</b>le, <b>wi</b>th <b>prece</b>dence), <b>cus</b>tom <b>attri</b>butes.
- **Lambda triggers** <b>l</b>et <b>yo</b>ur <b>co</b>de <b>ho</b>ok <b>in</b>to <b>t</b>he <b>log</b>in <b>lifec</b>ycle: <b>p</b>re <b>si</b>gn-<b>u</b>p, <b>po</b>st <b>confir</b>mation, <b>p</b>re <b>authent</b>ication, <b>po</b>st <b>authent</b>ication, **pre token generation** (<b>a</b>dd/<b>over</b>ride <b>cla</b>ims <b>a</b>nd <b>sco</b>pes), <b>cus</b>tom <b>mess</b>age, <b>cus</b>tom <b>au</b>th <b>chall</b>enge (<b>def</b>ine/<b>cre</b>ate/<b>ver</b>ify), <b>us</b>er <b>migra</b>tion (<b>imp</b>ort <b>use</b>rs <b>o</b>n <b>fir</b>st <b>log</b>in).
- **Integrations**: API <b>Gate</b>way **Cognito authorizer** (REST APIs) <b>o</b>r **JWT authorizer** (HTTP APIs), **Application Load Balancer (ALB) authentication**, AppSync, <b>Ampl</b>ify <b>Au</b>th.

**Identity pools in detail.**
- <b>Th</b>ey <b>exch</b>ange <b>tok</b>ens <b>fr</b>om <b>a</b> <b>us</b>er <b>po</b>ol, <b>a</b> <b>soc</b>ial IdP, SAML, OIDC, <b>o</b>r **developer-authenticated identities** (<b>yo</b>ur <b>o</b>wn <b>back</b>end <b>vouc</b>hes <b>f</b>or <b>t</b>he <b>us</b>er) <b>f</b>or **temporary AWS credentials**, <b>usi</b>ng <b>Secu</b>rity <b>Tok</b>en <b>Serv</b>ice (STS) `AssumeRoleWithWebIdentity` <b>und</b>er <b>t</b>he <b>ho</b>od.
- <b>T</b>wo <b>defa</b>ult <b>rol</b>es: **authenticated** <b>a</b>nd **unauthenticated (guest)**. **Role-based access control** <b>c</b>an <b>pi</b>ck <b>a</b> <b>ro</b>le <b>fr</b>om <b>tok</b>en <b>cla</b>ims/<b>gro</b>ups (<b>rul</b>es-<b>bas</b>ed <b>mapp</b>ing). **Attributes for access control** <b>m</b>ap <b>tok</b>en <b>cla</b>ims <b>t</b>o **principal tags** <b>f</b>or <b>Attri</b>bute-<b>Bas</b>ed <b>Acc</b>ess <b>Cont</b>rol (ABAC).
- **Per-user isolation**: <b>u</b>se <b>pol</b>icy <b>varia</b>bles <b>su</b>ch <b>a</b>s `${cognito-identity.amazonaws.com:sub}` <b>i</b>n <b>t</b>he <b>ro</b>le's <b>pol</b>icy <b>s</b>o <b>ea</b>ch <b>us</b>er <b>c</b>an <b>rea</b>ch <b>on</b>ly <b>the</b>ir <b>o</b>wn S3 <b>pre</b>fix <b>o</b>r DynamoDB <b>ite</b>ms.

**Other federation options.**
- **IAM Identity Center**: <b>workf</b>orce <b>sin</b>gle <b>si</b>gn-<b>o</b>n (SSO) <b>t</b>o <b>ma</b>ny AWS <b>acco</b>unts <b>a</b>nd <b>t</b>he CLI.
- <b>Dir</b>ect **IAM SAML/OIDC identity providers**, <b>f</b>or <b>exam</b>ple **GitHub Actions OIDC → role** <b>f</b>or <b>Conti</b>nuous <b>Integr</b>ation / <b>Conti</b>nuous <b>Deli</b>very (CI/CD) <b>pipel</b>ines <b>wi</b>th **no long-term keys** <b>sto</b>red.
- **IAM Roles Anywhere**: <b>o</b>n-<b>prem</b>ises <b>workl</b>oads <b>pres</b>ent <b>X</b>.509 <b>certif</b>icates <b>a</b>nd <b>rece</b>ive <b>tempo</b>rary <b>creden</b>tials.

**Choosing.**

| <b>Ne</b>ed | <b>Pi</b>ck |
|---|---|
| <b>A</b>pp <b>use</b>rs <b>si</b>gn <b>u</b>p/<b>i</b>n, <b>g</b>et JWTs, <b>ca</b>ll <b>yo</b>ur API | **User pool** |
| <b>A</b>pp <b>use</b>rs <b>ca</b>ll AWS <b>serv</b>ices (S3, DynamoDB) <b>dire</b>ctly | **Identity pool** (<b>oft</b>en <b>f</b>ed <b>b</b>y <b>a</b> <b>us</b>er <b>po</b>ol) |
| <b>Emplo</b>yees <b>l</b>og <b>i</b>n <b>t</b>o AWS <b>acco</b>unts/CLI | **IAM Identity Center** |
| CI <b>pipe</b>line/<b>o</b>n-<b>pr</b>em <b>work</b>load <b>nee</b>ds AWS <b>with</b>out <b>ke</b>ys | **OIDC provider + role** / **Roles Anywhere** |

**Exam traps**
- "<b>Use</b>rs <b>si</b>gn <b>i</b>n <b>wi</b>th <b>Goo</b>gle <b>a</b>nd <b>ca</b>ll <b>o</b>ur API" → **user pool (federated) + API Gateway Cognito/JWT authorizer**.
- "<b>Mob</b>ile <b>a</b>pp <b>uplo</b>ads <b>dire</b>ctly <b>t</b>o S3 <b>p</b>er <b>us</b>er" → **identity pool** + <b>p</b>er-<b>us</b>er <b>pol</b>icy <b>vari</b>able.
- "<b>Gue</b>st <b>use</b>rs <b>g</b>et <b>limi</b>ted <b>acc</b>ess" → **unauthenticated role**.
- "<b>A</b>dd <b>cus</b>tom <b>cla</b>ims <b>t</b>o <b>tok</b>ens" → **pre token generation trigger**.
- "CI <b>pipe</b>line <b>i</b>n GitHub <b>nee</b>ds AWS <b>acc</b>ess <b>with</b>out <b>ke</b>ys" → **OIDC provider + role**.

### Access control: fine-grained permissions, tokens, MFA (skill 2.1.2) `[also: DOP]`

**What it is.** "<b>Acc</b>ess <b>cont</b>rol" <b>i</b>s <b>deci</b>ding <b>exac</b>tly <b>w</b>ho <b>m</b>ay <b>d</b>o <b>wh</b>at. **Fine-grained** <b>mea</b>ns <b>goi</b>ng <b>bey</b>ond "<b>c</b>an <b>u</b>se DynamoDB" <b>t</b>o "<b>c</b>an <b>re</b>ad <b>on</b>ly <b>t</b>he <b>ite</b>ms <b>belon</b>ging <b>t</b>o <b>th</b>is <b>us</b>er".

**Fine-grained IAM conditions.** <b>A</b> <b>pol</b>icy's `Condition` <b>blo</b>ck <b>ad</b>ds <b>ext</b>ra <b>rul</b>es <b>usi</b>ng **condition keys**:
- `dynamodb:LeadingKeys`: <b>on</b>ly <b>ite</b>ms <b>who</b>se <b>parti</b>tion <b>k</b>ey <b>equ</b>als <b>a</b> <b>giv</b>en <b>val</b>ue (<b>t</b>he <b>us</b>er's ID).
- `dynamodb:Attributes`: <b>on</b>ly <b>cert</b>ain <b>attri</b>butes.
- `s3:prefix`: <b>on</b>ly <b>a</b> <b>fol</b>der <b>pa</b>th.
- `aws:ResourceTag` / `aws:PrincipalTag`: **ABAC**, <b>permis</b>sions <b>dri</b>ven <b>b</b>y <b>ta</b>gs (<b>e</b>.<b>g</b>. <b>a</b> <b>us</b>er <b>tag</b>ged `team=blue` <b>c</b>an <b>tou</b>ch <b>resou</b>rces <b>tag</b>ged `team=blue`).
- `aws:SourceIp`, `aws:SourceVpce` (<b>on</b>ly <b>v</b>ia <b>a</b> <b>giv</b>en VPC <b>endp</b>oint), `aws:SecureTransport` (HTTPS <b>on</b>ly), `aws:MultiFactorAuthPresent` (MFA <b>us</b>ed).

**Security tokens.** STS <b>sess</b>ion <b>tok</b>ens (<b>tempo</b>rary <b>creden</b>tials), <b>Cogn</b>ito JWTs, API <b>Gate</b>way **API keys** (<b>the</b>se <b>iden</b>tify <b>clie</b>nts <b>f</b>or <b>usa</b>ge <b>pla</b>ns <b>a</b>nd <b>throt</b>tling; <b>th</b>ey <b>a</b>re **not** <b>a</b>n <b>authent</b>ication <b>mecha</b>nism), <b>a</b>nd <b>Lam</b>bda <b>author</b>izers <b>th</b>at <b>vali</b>date <b>cus</b>tom/OAuth <b>tok</b>ens (<b>retur</b>ning <b>a</b>n IAM <b>pol</b>icy <b>pl</b>us <b>cont</b>ext, <b>cac</b>hed <b>f</b>or <b>a</b> <b>Ti</b>me <b>T</b>o <b>Li</b>ve [TTL]).

**API Gateway authorization options.** <b>Pi</b>ck <b>b</b>y <b>w</b>ho <b>i</b>s <b>call</b>ing:
- **IAM (SigV4 signing)**: AWS <b>princ</b>ipals <b>a</b>nd <b>serv</b>ice-<b>t</b>o-<b>serv</b>ice <b>cal</b>ls.
- **Cognito user pool authorizer** (REST) / **JWT authorizer** (HTTP API): <b>yo</b>ur <b>a</b>pp's <b>e</b>nd <b>use</b>rs.
- **Lambda authorizer** (<b>tok</b>en- <b>o</b>r <b>requ</b>est-<b>bas</b>ed): <b>cus</b>tom <b>sche</b>mes <b>su</b>ch <b>a</b>s <b>thi</b>rd-<b>par</b>ty OAuth <b>tok</b>ens, API <b>tok</b>ens, IP/<b>hea</b>der <b>che</b>cks.
- **Resource policies**: <b>rest</b>rict <b>b</b>y <b>acco</b>unt, <b>Inte</b>rnet <b>Prot</b>ocol (IP) <b>o</b>r VPC <b>endp</b>oint; <b>requ</b>ired <b>f</b>or <b>priv</b>ate APIs <b>a</b>nd <b>cro</b>ss-<b>acco</b>unt <b>acc</b>ess.
- **Mutual Transport Layer Security (TLS)**: <b>cli</b>ent <b>certif</b>icates.

**MFA** <b>ad</b>ds <b>a</b> <b>sec</b>ond <b>pro</b>of (<b>somet</b>hing <b>y</b>ou <b>ha</b>ve) <b>t</b>o <b>a</b> <b>pass</b>word. <b>Cogn</b>ito <b>us</b>er <b>po</b>ol MFA <b>prot</b>ects <b>a</b>pp <b>use</b>rs; IAM MFA <b>prot</b>ects AWS <b>use</b>rs. <b>Enfo</b>rce <b>i</b>t <b>i</b>n <b>poli</b>cies <b>wi</b>th `aws:MultiFactorAuthPresent`. <b>T</b>o <b>g</b>et MFA-<b>bac</b>ked <b>tempo</b>rary <b>creden</b>tials <b>fr</b>om <b>t</b>he CLI <b>u</b>se `sts:GetSessionToken --serial-number --token-code`.

**Amazon Verified Permissions** (<b>fi</b>ne-<b>grai</b>ned <b>applic</b>ation <b>authori</b>zation <b>usi</b>ng <b>Ced</b>ar <b>poli</b>cies) <b>i</b>s <b>a</b> <b>rela</b>ted <b>serv</b>ice <b>i</b>f <b>i</b>t <b>appe</b>ars.

**Exam traps**
- "<b>Ea</b>ch <b>us</b>er <b>c</b>an <b>on</b>ly <b>re</b>ad <b>the</b>ir <b>o</b>wn DynamoDB <b>ite</b>ms" → **`dynamodb:LeadingKeys` with the Cognito identity ID**.
- "<b>Thi</b>rd-<b>par</b>ty OAuth <b>tok</b>ens <b>mu</b>st <b>autho</b>rize API <b>cal</b>ls" → **Lambda authorizer**.
- "<b>Serv</b>ice-<b>t</b>o-<b>serv</b>ice <b>cal</b>ls <b>wi</b>th AWS <b>creden</b>tials" → **IAM auth (SigV4)**.
- "<b>U</b>se <b>a</b>n API <b>k</b>ey <b>t</b>o <b>sec</b>ure <b>t</b>he API" → <b>wro</b>ng; API <b>ke</b>ys <b>a</b>re <b>n</b>ot <b>authent</b>ication.

### Programmatic access and authenticated calls (skills 2.1.3, 2.1.5) `[also: DOP]`

**What it is.** "<b>Progra</b>mmatic <b>acc</b>ess" <b>mea</b>ns <b>co</b>de <b>o</b>r <b>t</b>he <b>comm</b>and <b>li</b>ne (<b>n</b>ot <b>t</b>he <b>cons</b>ole) <b>call</b>ing AWS. <b>Eve</b>ry <b>ca</b>ll <b>mu</b>st <b>b</b>e **signed** <b>wi</b>th <b>creden</b>tials <b>s</b>o AWS <b>kno</b>ws <b>w</b>ho <b>se</b>nt <b>i</b>t <b>a</b>nd <b>th</b>at <b>i</b>t <b>w</b>as <b>n</b>ot <b>alte</b>red.

**Ways to get credentials, from best to worst.**
1. **IAM roles for compute**: <b>t</b>he <b>plat</b>form <b>han</b>ds <b>t</b>he <b>prog</b>ram <b>tempo</b>rary <b>creden</b>tials: <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud (EC2) <b>inst</b>ance <b>prof</b>ile, <b>Lam</b>bda <b>execu</b>tion <b>ro</b>le, <b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice (ECS) <b>ta</b>sk <b>ro</b>le, <b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice (EKS) <b>P</b>od <b>Iden</b>tity / IAM <b>Rol</b>es <b>f</b>or <b>Serv</b>ice <b>Acco</b>unts (IRSA). <b>Noth</b>ing <b>t</b>o <b>sto</b>re.
2. **IAM Identity Center** <b>sho</b>rt-<b>te</b>rm <b>Comm</b>and <b>Li</b>ne <b>Inter</b>face (CLI) <b>creden</b>tials (`aws configure sso`, `aws sso login`).
3. **Federation** <b>wi</b>th OIDC/SAML.
4. **IAM Roles Anywhere**.
5. **IAM user access keys**: <b>lo</b>ng-<b>liv</b>ed <b>k</b>ey <b>pai</b>rs; <b>la</b>st <b>res</b>ort. <b>Rot</b>ate, <b>gi</b>ve <b>lea</b>st <b>privi</b>lege, <b>nev</b>er <b>com</b>mit <b>t</b>o <b>sou</b>rce <b>cont</b>rol.

**Credential files.** `~/.aws/credentials` <b>hol</b>ds <b>ke</b>ys <b>p</b>er <b>prof</b>ile. `~/.aws/config` <b>hol</b>ds <b>Reg</b>ion, <b>out</b>put <b>for</b>mat, `role_arn` + `source_profile` (<b>t</b>o <b>ass</b>ume <b>a</b> <b>ro</b>le <b>automat</b>ically), `mfa_serial`, `sso_session`, `credential_process`.

**SigV4: how calls are authenticated.** <b>Soft</b>ware <b>Develo</b>pment <b>Ki</b>ts (SDKs) <b>a</b>nd <b>t</b>he CLI <b>si</b>gn <b>ea</b>ch <b>requ</b>est <b>wi</b>th **Signature Version 4 (SigV4)**: <b>a</b> <b>signa</b>ture <b>comp</b>uted <b>fr</b>om <b>t</b>he <b>met</b>hod, <b>pa</b>th, <b>head</b>ers, <b>payl</b>oad <b>ha</b>sh <b>a</b>nd <b>times</b>tamp <b>usi</b>ng <b>yo</b>ur <b>sec</b>ret <b>k</b>ey (<b>t</b>he <b>sec</b>ret <b>k</b>ey <b>its</b>elf <b>i</b>s <b>nev</b>er <b>se</b>nt). <b>Tempo</b>rary <b>creden</b>tials <b>al</b>so <b>se</b>nd <b>a</b> **session token**. <b>Requ</b>ests <b>exp</b>ire <b>aft</b>er <b>roug</b>hly 5–15 <b>minu</b>tes, <b>s</b>o <b>a</b> <b>wro</b>ng <b>clo</b>ck <b>cau</b>ses `SignatureDoesNotMatch` / `RequestExpired`. <b>Call</b>ing <b>a</b>n **IAM-protected API Gateway** <b>o</b>r <b>a</b> **Lambda function URL** <b>wi</b>th `AWS_IAM` <b>au</b>th <b>fr</b>om <b>yo</b>ur <b>o</b>wn <b>co</b>de <b>mea</b>ns <b>y</b>ou <b>mu</b>st SigV4-<b>si</b>gn <b>t</b>he <b>requ</b>est (SDK <b>sig</b>ner, `aws-sigv4` <b>libra</b>ries, <b>Ampl</b>ify). **SigV4a** <b>exte</b>nds <b>sign</b>ing <b>t</b>o <b>mul</b>ti-<b>Reg</b>ion <b>endpo</b>ints (<b>e</b>.<b>g</b>. S3 <b>Mul</b>ti-<b>Reg</b>ion <b>Acc</b>ess <b>Poi</b>nts).

**Common errors.**
- `UnrecognizedClientException` / `InvalidClientTokenId` → <b>b</b>ad <b>acc</b>ess <b>k</b>ey.
- `ExpiredToken` → <b>tempo</b>rary <b>creden</b>tials <b>expi</b>red; <b>refr</b>esh/<b>ass</b>ume <b>t</b>he <b>ro</b>le <b>aga</b>in.
- `AccessDenied` / `UnauthorizedOperation` → <b>creden</b>tials <b>fi</b>ne, <b>permis</b>sions <b>miss</b>ing.
- `SignatureDoesNotMatch` → <b>wro</b>ng <b>sec</b>ret, <b>clo</b>ck <b>sk</b>ew, <b>o</b>r <b>requ</b>est <b>modi</b>fied <b>aft</b>er <b>sign</b>ing.

**Exam traps**
- "<b>Devel</b>oper <b>nee</b>ds CLI <b>acc</b>ess <b>with</b>out <b>lo</b>ng-<b>te</b>rm <b>ke</b>ys" → **Identity Center SSO profile**.
- "<b>Ca</b>ll IAM-<b>autho</b>rized API <b>Gate</b>way <b>fr</b>om <b>a</b> <b>Lam</b>bda" → **SigV4-sign the request** <b>wi</b>th <b>t</b>he <b>func</b>tion's <b>ro</b>le <b>creden</b>tials.
- "`ExpiredToken` <b>aft</b>er <b>a</b>n <b>ho</b>ur" → <b>refr</b>esh/<b>ass</b>ume <b>t</b>he <b>ro</b>le <b>aga</b>in.

### Presigned URLs and signed CloudFront access (skill 2.1.4) `[also: SAA]`

**What it is.** <b>A</b> **presigned URL** <b>i</b>s <b>a</b> <b>nor</b>mal <b>li</b>nk <b>wi</b>th <b>a</b> <b>signa</b>ture <b>bak</b>ed <b>i</b>n <b>th</b>at <b>le</b>ts <b>whoe</b>ver <b>hol</b>ds <b>i</b>t <b>perf</b>orm **one specific action** (<b>down</b>load <b>o</b>r <b>upl</b>oad <b>o</b>ne <b>obj</b>ect) **for a limited time**, <b>ev</b>en <b>tho</b>ugh <b>th</b>ey <b>ha</b>ve <b>n</b>o AWS <b>creden</b>tials. <b>Thi</b>nk <b>o</b>f <b>a</b> <b>hot</b>el <b>k</b>ey <b>ca</b>rd <b>th</b>at <b>ope</b>ns <b>o</b>ne <b>ro</b>om <b>unt</b>il <b>chec</b>kout. <b>I</b>t <b>le</b>ts <b>y</b>ou <b>ke</b>ep <b>a</b> <b>buc</b>ket <b>priv</b>ate <b>whi</b>le <b>sti</b>ll <b>shar</b>ing <b>indiv</b>idual <b>fil</b>es.

**S3 presigned URLs.**
- <b>Gener</b>ated <b>b</b>y <b>yo</b>ur <b>co</b>de <b>wi</b>th <b>t</b>he SDK (`generate_presigned_url`, `getSignedUrl`, <b>o</b>r `PresignedPost` <b>f</b>or <b>brow</b>ser <b>fo</b>rm <b>uplo</b>ads) <b>usi</b>ng <b>t</b>he **signer's credentials**. <b>Gra</b>nts <b>ti</b>me-<b>limi</b>ted `GET` (<b>down</b>load) <b>o</b>r `PUT`/`POST` (<b>upl</b>oad).
- **Expiry**: <b>u</b>p <b>t</b>o **7 days** <b>wh</b>en <b>sig</b>ned <b>wi</b>th IAM <b>us</b>er <b>lo</b>ng-<b>te</b>rm <b>creden</b>tials (SigV4); <b>b</b>ut <b>limi</b>ted <b>b</b>y <b>t</b>he **session's expiry** <b>wh</b>en <b>sig</b>ned <b>wi</b>th <b>tempo</b>rary <b>creden</b>tials (<b>a</b> <b>Lam</b>bda <b>ro</b>le's URL <b>di</b>es <b>wh</b>en <b>i</b>ts <b>sess</b>ion <b>tok</b>en <b>expi</b>res, <b>u</b>p <b>t</b>o ~12 <b>h</b> <b>a</b>nd <b>oft</b>en <b>le</b>ss); <b>cons</b>ole-<b>gener</b>ated <b>lin</b>ks <b>la</b>st <b>u</b>p <b>t</b>o 12 <b>h</b>.
- <b>T</b>he URL <b>wor</b>ks <b>on</b>ly <b>i</b>f <b>t</b>he **signer still has permission when it is used**; <b>t</b>o <b>rev</b>oke, <b>rem</b>ove <b>t</b>he <b>sig</b>ner's <b>permis</b>sions.
- **Upload pattern**: <b>t</b>he <b>cli</b>ent <b>as</b>ks <b>yo</b>ur API <b>f</b>or <b>a</b> <b>presi</b>gned PUT URL <b>a</b>nd <b>uplo</b>ads **directly to S3**, <b>s</b>o <b>t</b>he <b>fi</b>le <b>nev</b>er <b>pas</b>ses <b>thro</b>ugh <b>yo</b>ur <b>serv</b>ers. <b>Presi</b>gned POST **conditions** <b>rest</b>rict <b>cont</b>ent <b>ty</b>pe <b>a</b>nd <b>si</b>ze.

**CloudFront signed URLs and signed cookies.** CloudFront <b>i</b>s <b>t</b>he <b>Cont</b>ent <b>Deli</b>very <b>Netw</b>ork (CDN) <b>th</b>at <b>ser</b>ves <b>cac</b>hed <b>cop</b>ies <b>fr</b>om <b>ed</b>ge <b>locat</b>ions. <b>F</b>or **private content** <b>ser</b>ved <b>thro</b>ugh CloudFront (<b>wi</b>th <b>t</b>he S3 <b>ori</b>gin <b>loc</b>ked <b>do</b>wn <b>b</b>y **Origin Access Control [OAC]**) <b>y</b>ou <b>si</b>gn <b>acc</b>ess <b>usi</b>ng <b>a</b> **key group** (<b>hol</b>ds <b>yo</b>ur <b>pub</b>lic <b>k</b>ey; <b>y</b>ou <b>si</b>gn <b>wi</b>th <b>t</b>he <b>priv</b>ate <b>k</b>ey). <b>A</b> **canned policy** <b>cov</b>ers <b>o</b>ne URL <b>wi</b>th <b>on</b>ly <b>a</b>n <b>exp</b>iry; <b>a</b> **custom policy** <b>all</b>ows <b>wildc</b>ards, <b>a</b> <b>sta</b>rt <b>ti</b>me <b>a</b>nd <b>a</b>n IP <b>ran</b>ge. <b>U</b>se <b>a</b> **signed URL** <b>f</b>or <b>o</b>ne <b>fi</b>le (<b>o</b>r <b>clie</b>nts <b>th</b>at <b>can</b>not <b>u</b>se <b>cook</b>ies); <b>u</b>se **signed cookies** <b>f</b>or <b>ma</b>ny <b>fil</b>es (<b>e</b>.<b>g</b>. <b>vid</b>eo <b>segm</b>ents, <b>a</b> <b>who</b>le <b>si</b>te <b>sect</b>ion) <b>with</b>out <b>chan</b>ging <b>ea</b>ch URL.

**Exam traps**
- "<b>L</b>et <b>use</b>rs <b>upl</b>oad <b>dire</b>ctly <b>t</b>o S3 <b>fr</b>om <b>t</b>he <b>brow</b>ser <b>secu</b>rely" → **presigned PUT/POST URL**.
- "<b>Prem</b>ium <b>use</b>rs <b>acc</b>ess <b>a</b>ll <b>vid</b>eos <b>i</b>n <b>a</b> <b>pa</b>th <b>v</b>ia CloudFront" → **signed cookies**.
- "<b>Presi</b>gned URL <b>sto</b>ps <b>work</b>ing <b>aft</b>er <b>a</b>n <b>ho</b>ur <b>alth</b>ough <b>exp</b>iry <b>i</b>s 7 <b>da</b>ys" → <b>sig</b>ned <b>wi</b>th **temporary credentials** <b>th</b>at <b>expi</b>red.

### Permissions for IAM principals and resources (skill 2.1.6) `[also: DOP, SAA]`

**What it is.** IAM (<b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement) <b>i</b>s AWS's <b>permi</b>ssion <b>sys</b>tem. <b>A</b> **principal** <b>i</b>s <b>whoe</b>ver <b>mak</b>es <b>a</b> <b>requ</b>est (<b>a</b> <b>us</b>er, <b>a</b> <b>ro</b>le, <b>a</b> <b>serv</b>ice). <b>A</b> **policy** <b>i</b>s <b>a</b> JSON <b>docu</b>ment <b>list</b>ing <b>wh</b>at <b>i</b>s <b>allo</b>wed <b>o</b>r <b>den</b>ied. <b>A</b> **role** <b>i</b>s <b>a</b>n <b>iden</b>tity <b>wi</b>th <b>permis</b>sions <b>b</b>ut <b>n</b>o <b>pass</b>word: <b>anyt</b>hing <b>trus</b>ted <b>c</b>an <b>tempor</b>arily "<b>p</b>ut <b>i</b>t <b>o</b>n".

**Two kinds of policy.**
- **Identity-based policies** <b>att</b>ach <b>t</b>o <b>use</b>rs, <b>gro</b>ups <b>o</b>r <b>rol</b>es ("<b>th</b>is <b>per</b>son <b>m</b>ay <b>d</b>o <b>X</b>"). <b>Typ</b>es: AWS <b>mana</b>ged, <b>cust</b>omer <b>mana</b>ged, <b>inl</b>ine.
- **Resource-based policies** <b>att</b>ach <b>t</b>o <b>a</b> <b>reso</b>urce <b>a</b>nd <b>na</b>me <b>a</b> `Principal` ("<b>th</b>is <b>thi</b>ng <b>m</b>ay <b>b</b>e <b>us</b>ed <b>b</b>y <b>Y</b>"): S3 <b>buc</b>ket <b>pol</b>icy, <b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice (SQS) <b>que</b>ue <b>pol</b>icy, <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice (SNS) <b>top</b>ic <b>pol</b>icy, **Lambda function policy** (<b>w</b>ho <b>c</b>an <b>inv</b>oke), <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice (KMS) <b>k</b>ey <b>pol</b>icy, <b>Secr</b>ets <b>Mana</b>ger <b>sec</b>ret <b>pol</b>icy, <b>Elas</b>tic <b>Conta</b>iner <b>Regi</b>stry (ECR) <b>repos</b>itory <b>pol</b>icy, API <b>Gate</b>way <b>reso</b>urce <b>pol</b>icy, EventBridge <b>b</b>us <b>pol</b>icy.

**Service principals.** AWS <b>serv</b>ices <b>al</b>so <b>a</b>ct. <b>A</b> <b>ro</b>le's **trust policy** <b>nam</b>es <b>w</b>ho <b>m</b>ay <b>ass</b>ume <b>i</b>t (`"Principal": {"Service": "lambda.amazonaws.com"}` <b>le</b>ts <b>Lam</b>bda <b>u</b>se <b>t</b>he <b>ro</b>le). <b>I</b>n <b>reso</b>urce <b>poli</b>cies <b>u</b>se <b>e</b>.<b>g</b>. `s3.amazonaws.com` <b>toge</b>ther <b>wi</b>th `aws:SourceArn` / `aws:SourceAccount` <b>condi</b>tions <b>t</b>o <b>prev</b>ent <b>t</b>he **confused deputy** <b>prob</b>lem (<b>anot</b>her <b>cust</b>omer <b>tric</b>king <b>a</b> <b>serv</b>ice <b>in</b>to <b>act</b>ing <b>o</b>n <b>yo</b>ur <b>reso</b>urce).

**Lambda and ECS have two roles each, a favorite exam topic.**
- **Lambda**: **execution role** = <b>wh</b>at <b>t</b>he <b>func</b>tion <b>c</b>an <b>d</b>o; **resource policy** = <b>w</b>ho <b>c</b>an <b>inv</b>oke <b>i</b>t.
- **ECS**: **task role** = <b>permis</b>sions <b>f</b>or <b>yo</b>ur <b>applic</b>ation <b>co</b>de; **task execution role** = <b>permis</b>sions <b>f</b>or ECS <b>its</b>elf <b>t</b>o <b>pu</b>ll <b>ima</b>ges <b>fr</b>om ECR, <b>wri</b>te <b>lo</b>gs, <b>a</b>nd <b>fet</b>ch <b>secr</b>ets <b>f</b>or <b>injec</b>tion.

**Limiting power.** **Permissions boundaries** <b>c</b>ap <b>t</b>he <b>maxi</b>mum <b>a</b> <b>ro</b>le <b>c</b>an <b>g</b>et (<b>s</b>o <b>devel</b>opers <b>c</b>an <b>cre</b>ate <b>rol</b>es <b>saf</b>ely). **Service Control Policies (SCPs)** <b>a</b>re <b>organi</b>zation-<b>wi</b>de <b>guard</b>rails <b>acr</b>oss <b>acco</b>unts. **Session policies** <b>rest</b>rict <b>o</b>ne <b>assu</b>med <b>sess</b>ion <b>furt</b>her.

**How a decision is made (evaluation).** <b>A</b>n **explicit deny always wins**. <b>Wit</b>hin <b>o</b>ne <b>acco</b>unt, <b>acc</b>ess <b>i</b>s <b>allo</b>wed <b>b</b>y <b>a</b>n <b>iden</b>tity **or** <b>a</b> <b>reso</b>urce <b>pol</b>icy. **Cross-account** <b>acc</b>ess <b>nee</b>ds **both** <b>sid</b>es <b>t</b>o <b>all</b>ow. <b>Eve</b>ry <b>ceil</b>ing (SCP, <b>boun</b>dary, <b>sess</b>ion <b>pol</b>icy) <b>mu</b>st <b>al</b>so <b>all</b>ow.

**Policy elements.** `Effect` (<b>All</b>ow/<b>De</b>ny), `Action` (<b>wildc</b>ards <b>li</b>ke `s3:Get*`), `NotAction`, `Resource` (<b>Ama</b>zon <b>Reso</b>urce <b>Nam</b>es, ARNs; <b>e</b>.<b>g</b>. `arn:aws:s3:::bucket/*` <b>f</b>or <b>obje</b>cts <b>v</b>s `arn:aws:s3:::bucket` <b>f</b>or `ListBucket`), `Condition`, <b>a</b>nd **policy variables** (`${aws:username}`, `${aws:PrincipalTag/team}`, `${cognito-identity.amazonaws.com:sub}`).

**Tools.** **IAM Access Analyzer** (<b>valid</b>ates <b>poli</b>cies, <b>gener</b>ates <b>th</b>em <b>fr</b>om CloudTrail <b>acti</b>vity, <b>fin</b>ds <b>exte</b>rnal <b>acc</b>ess) <b>a</b>nd <b>t</b>he **IAM policy simulator**.

**Exam traps**
- "<b>Lam</b>bda <b>ge</b>ts AccessDenied <b>writ</b>ing <b>t</b>o DynamoDB" → <b>a</b>dd <b>permi</b>ssion <b>t</b>o <b>t</b>he **execution role**.
- "S3 <b>c</b>an't <b>inv</b>oke <b>Lam</b>bda" → **Lambda resource policy**.
- "ECS <b>c</b>an't <b>pu</b>ll <b>ima</b>ge" → **task execution role**.
- "<b>All</b>ow <b>on</b>ly `ListBucket` <b>o</b>n <b>t</b>he <b>buc</b>ket <b>a</b>nd `GetObject` <b>o</b>n <b>obje</b>cts" → <b>t</b>wo <b>reso</b>urce ARNs (`bucket` <b>a</b>nd `bucket/*`).

### Assuming IAM roles (skill 2.1.7) `[also: DOP, SAA]`

**What it is.** **Assuming a role** <b>mea</b>ns <b>tempor</b>arily <b>tak</b>ing <b>o</b>n <b>a</b> <b>ro</b>le's <b>permis</b>sions. <b>Y</b>ou <b>ca</b>ll STS `AssumeRole`; <b>i</b>f <b>y</b>ou <b>a</b>re <b>trus</b>ted, STS <b>retu</b>rns **temporary credentials** (<b>acc</b>ess <b>k</b>ey, <b>sec</b>ret, <b>sess</b>ion <b>tok</b>en, <b>expir</b>ation). <b>I</b>t <b>i</b>s <b>h</b>ow <b>cro</b>ss-<b>acco</b>unt <b>acc</b>ess, <b>thi</b>rd-<b>par</b>ty <b>acc</b>ess <b>a</b>nd <b>lea</b>st-<b>privi</b>lege <b>wo</b>rk <b>with</b>out <b>shar</b>ing <b>lo</b>ng-<b>te</b>rm <b>ke</b>ys.

**AssumeRole parameters.** `RoleArn`; `RoleSessionName` (<b>sho</b>ws <b>i</b>n CloudTrail <b>s</b>o <b>y</b>ou <b>c</b>an <b>te</b>ll <b>w</b>ho <b>d</b>id <b>wh</b>at); `DurationSeconds` (900 <b>s</b> <b>u</b>p <b>t</b>o <b>t</b>he <b>ro</b>le's <b>m</b>ax <b>sess</b>ion <b>dura</b>tion, 1–12 <b>h</b>; **role chaining, i.e. assuming a role from a role, is limited to 1 h**); `ExternalId` (<b>a</b> <b>sha</b>red <b>sec</b>ret <b>f</b>or <b>thi</b>rd-<b>par</b>ty <b>acc</b>ess); `SerialNumber`/`TokenCode` (MFA); `Policy`/`PolicyArns` (<b>sess</b>ion <b>poli</b>cies <b>th</b>at <b>furt</b>her <b>rest</b>rict); `Tags` (<b>sess</b>ion <b>ta</b>gs <b>f</b>or ABAC); `SourceIdentity`.

**Requirements.** <b>T</b>he <b>ro</b>le's **trust policy** <b>mu</b>st <b>all</b>ow <b>t</b>he <b>cal</b>ler (`sts:AssumeRole`), **and** <b>t</b>he <b>cal</b>ler's <b>iden</b>tity <b>pol</b>icy <b>mu</b>st <b>all</b>ow `sts:AssumeRole` <b>o</b>n <b>th</b>at <b>ro</b>le (<b>f</b>or <b>cro</b>ss-<b>acco</b>unt <b>bo</b>th <b>sid</b>es <b>mu</b>st <b>agr</b>ee).

**Other STS APIs.** `AssumeRoleWithWebIdentity` (OIDC <b>tok</b>ens: <b>Cogn</b>ito <b>iden</b>tity <b>poo</b>ls, EKS IRSA, GitHub <b>Acti</b>ons), `AssumeRoleWithSAML`, `GetSessionToken` (MFA <b>f</b>or IAM <b>use</b>rs), `GetCallerIdentity` ("<b>w</b>ho <b>a</b>m <b>I</b>?", <b>nee</b>ds <b>n</b>o <b>permis</b>sions), `DecodeAuthorizationMessage` (<b>dec</b>ode <b>a</b>n <b>enco</b>ded <b>den</b>ial <b>mess</b>age).

**In code/CLI.** <b>A</b> <b>prof</b>ile <b>wi</b>th `role_arn` + `source_profile` (+ `mfa_serial`) <b>assu</b>mes <b>automat</b>ically <b>a</b>nd <b>cac</b>hes <b>creden</b>tials. <b>I</b>n <b>a</b>n SDK <b>ca</b>ll `assume_role(...)` <b>a</b>nd <b>bui</b>ld <b>serv</b>ice <b>clie</b>nts <b>fr</b>om <b>t</b>he <b>retu</b>rned <b>creden</b>tials (<b>refr</b>esh <b>bef</b>ore <b>th</b>ey <b>exp</b>ire).

**Exam traps**
- "<b>A</b>pp <b>i</b>n <b>acco</b>unt <b>A</b> <b>mu</b>st <b>wri</b>te <b>t</b>o <b>a</b> <b>buc</b>ket <b>i</b>n <b>acco</b>unt <b>B</b>" → <b>ro</b>le <b>i</b>n <b>B</b> <b>trus</b>ted <b>b</b>y <b>A</b> (+ <b>A</b>'s <b>pol</b>icy <b>all</b>ows AssumeRole), <b>o</b>r <b>a</b> <b>buc</b>ket <b>pol</b>icy <b>i</b>n <b>B</b>.
- "<b>Thi</b>rd-<b>par</b>ty SaaS <b>nee</b>ds <b>acc</b>ess" → <b>ro</b>le <b>wi</b>th <b>a</b>n **external ID**.
- "<b>Che</b>ck <b>whi</b>ch <b>iden</b>tity <b>t</b>he <b>co</b>de <b>ru</b>ns <b>a</b>s" → **`GetCallerIdentity`**.

---

## Task 2.2: Encryption and sensitive data

**Encryption in 60 seconds.** **Encryption** <b>scram</b>bles <b>da</b>ta <b>wi</b>th <b>a</b> **key** <b>s</b>o <b>on</b>ly <b>some</b>one <b>wi</b>th <b>t</b>he <b>k</b>ey <b>c</b>an <b>re</b>ad <b>i</b>t. **Symmetric** <b>encry</b>ption <b>us</b>es <b>o</b>ne <b>sha</b>red <b>k</b>ey <b>t</b>o <b>lo</b>ck <b>a</b>nd <b>unl</b>ock (<b>fa</b>st; AES-256 <b>i</b>s <b>t</b>he <b>stan</b>dard). **Asymmetric** <b>us</b>es <b>a</b> <b>k</b>ey <b>pa</b>ir: <b>a</b> **public** <b>k</b>ey <b>any</b>one <b>c</b>an <b>ha</b>ve (<b>t</b>o <b>lo</b>ck, <b>o</b>r <b>t</b>o <b>ver</b>ify <b>signa</b>tures) <b>a</b>nd <b>a</b> **private** <b>k</b>ey <b>ke</b>pt <b>sec</b>ret (<b>t</b>o <b>unl</b>ock, <b>o</b>r <b>t</b>o <b>si</b>gn). **Encryption at rest** <b>prot</b>ects <b>sto</b>red <b>da</b>ta (<b>dis</b>ks, <b>buck</b>ets, <b>datab</b>ases); **encryption in transit** <b>prot</b>ects <b>da</b>ta <b>mov</b>ing <b>ov</b>er <b>a</b> <b>netw</b>ork (TLS/HTTPS). **Hashing** <b>tur</b>ns <b>da</b>ta <b>in</b>to <b>a</b> <b>fix</b>ed <b>finger</b>print <b>th</b>at <b>can</b>not <b>b</b>e <b>reve</b>rsed; <b>a</b>n **HMAC** <b>i</b>s <b>a</b> <b>ha</b>sh <b>wi</b>th <b>a</b> <b>sec</b>ret <b>k</b>ey, <b>prov</b>ing <b>da</b>ta <b>w</b>as <b>n</b>ot <b>tamp</b>ered <b>wi</b>th.

### Encryption at rest and in transit (skill 2.2.1) `[also: SAA]`

**At rest.** <b>Mo</b>st AWS <b>serv</b>ices <b>encr</b>ypt <b>sto</b>red <b>da</b>ta <b>usi</b>ng <b>ke</b>ys <b>mana</b>ged <b>i</b>n **AWS Key Management Service (KMS)**; <b>y</b>ou <b>usua</b>lly <b>ju</b>st <b>swi</b>tch <b>i</b>t <b>o</b>n. <b>Cove</b>rage:
- **S3**: <b>Ser</b>ver-<b>Si</b>de <b>Encry</b>ption <b>wi</b>th S3-<b>mana</b>ged <b>ke</b>ys (SSE-S3, <b>n</b>ow <b>t</b>he <b>defa</b>ult), <b>wi</b>th KMS <b>ke</b>ys (SSE-KMS), <b>du</b>al-<b>lay</b>er <b>wi</b>th KMS <b>ke</b>ys (DSSE-KMS), <b>o</b>r <b>wi</b>th <b>Cust</b>omer-<b>prov</b>ided <b>ke</b>ys (SSE-<b>C</b>); <b>defa</b>ult <b>buc</b>ket <b>encry</b>ption; **Bucket Keys** <b>red</b>uce KMS <b>cal</b>ls (<b>a</b>nd <b>co</b>st).
- **DynamoDB**: <b>alw</b>ays <b>encry</b>pted (AWS <b>own</b>ed, AWS <b>mana</b>ged, <b>o</b>r <b>cust</b>omer <b>mana</b>ged <b>k</b>ey).
- **RDS/Aurora**: <b>ena</b>ble <b>a</b>t <b>crea</b>tion (<b>t</b>o <b>encr</b>ypt <b>a</b>n <b>exis</b>ting <b>data</b>base, <b>co</b>py <b>a</b> <b>snap</b>shot <b>wi</b>th <b>encry</b>ption <b>o</b>n <b>a</b>nd <b>rest</b>ore).
- **Elastic Block Store (EBS)**: <b>encry</b>ption <b>b</b>y <b>defa</b>ult <b>opt</b>ion. **Elastic File System (EFS)**: <b>a</b>t <b>crea</b>tion.
- **SQS**: <b>Ser</b>ver-<b>Si</b>de <b>Encry</b>ption <b>wi</b>th SQS-<b>own</b>ed <b>ke</b>ys (SSE-SQS) <b>o</b>r SSE-KMS. **SNS**: SSE-KMS. **Kinesis**: SSE-KMS.
- **CloudWatch Logs**: KMS <b>k</b>ey <b>o</b>n <b>t</b>he <b>l</b>og <b>gro</b>up. **Lambda environment variables**: KMS. **Secrets Manager / Parameter Store SecureString**: KMS. <b>Al</b>so ECR, <b>St</b>ep <b>Funct</b>ions, <b>a</b>nd ElastiCache (<b>a</b>t-<b>re</b>st <b>opt</b>ion).

**In transit.**
- **TLS/HTTPS** <b>i</b>s <b>us</b>ed <b>f</b>or <b>a</b>ll AWS API <b>endpo</b>ints (<b>t</b>he SDK <b>defa</b>ult). <b>Enfo</b>rce HTTPS-<b>on</b>ly <b>f</b>or S3 <b>wi</b>th <b>a</b> <b>buc</b>ket <b>pol</b>icy <b>th</b>at **denies when `aws:SecureTransport` is false**.
- API <b>Gate</b>way <b>endpo</b>ints <b>a</b>re HTTPS-<b>on</b>ly (<b>wi</b>th <b>mini</b>mum-TLS-1.2 <b>secu</b>rity <b>pol</b>icy <b>opti</b>ons).
- **ALB / Network Load Balancer (NLB)**: TLS <b>liste</b>ners <b>wi</b>th ACM <b>certif</b>icates <b>a</b>nd TLS <b>secu</b>rity <b>poli</b>cies.
- **CloudFront**: <b>vie</b>wer <b>prot</b>ocol <b>pol</b>icy (<b>redi</b>rect <b>t</b>o HTTPS / HTTPS <b>on</b>ly) <b>pl</b>us HTTPS <b>t</b>o <b>t</b>he <b>ori</b>gin.
- **RDS**: <b>Sec</b>ure <b>Sock</b>ets <b>Lay</b>er (SSL)/TLS: <b>down</b>load <b>t</b>he RDS CA <b>bun</b>dle <b>a</b>nd <b>u</b>se `sslmode=verify-full`; <b>for</b>ce <b>i</b>t <b>wi</b>th `rds.force_ssl` / `require_secure_transport`.
- **ElastiCache** <b>i</b>n-<b>tran</b>sit <b>encry</b>ption (TLS). **Mutual TLS (mTLS)**: <b>bo</b>th <b>sid</b>es <b>pres</b>ent <b>certif</b>icates, <b>suppo</b>rted <b>o</b>n ALB <b>o</b>r API <b>Gate</b>way <b>v</b>ia <b>tru</b>st <b>sto</b>res. **VPN / Internet Protocol Security (IPsec)** <b>f</b>or <b>netw</b>ork <b>lin</b>ks.

**Exam traps**
- "<b>Ens</b>ure <b>a</b>ll S3 <b>acc</b>ess <b>us</b>es HTTPS" → **`aws:SecureTransport` deny**.
- "<b>Encr</b>ypt <b>a</b>n <b>exis</b>ting <b>unencr</b>ypted RDS" → **snapshot → encrypted copy → restore**.
- "<b>Eve</b>ry <b>encr</b>ypt/<b>decr</b>ypt <b>mu</b>st <b>b</b>e <b>audit</b>able <b>wi</b>th <b>o</b>ur <b>o</b>wn <b>k</b>ey" → **SSE-KMS with a customer managed key**.

### Managing certificates: ACM and AWS Private CA (skill 2.2.2) `[also: SAA]`

**What a certificate is.** <b>A</b> **TLS certificate** <b>i</b>s <b>a</b> <b>digi</b>tal ID <b>ca</b>rd <b>f</b>or <b>a</b> <b>webs</b>ite <b>o</b>r <b>serv</b>ice: <b>i</b>t <b>bin</b>ds <b>a</b> <b>dom</b>ain <b>na</b>me <b>t</b>o <b>a</b> <b>pub</b>lic <b>k</b>ey <b>a</b>nd <b>i</b>s <b>sig</b>ned <b>b</b>y <b>a</b> **Certificate Authority (CA)** <b>th</b>at <b>brow</b>sers/<b>clie</b>nts <b>tru</b>st. <b>I</b>t <b>i</b>s <b>wh</b>at <b>mak</b>es <b>t</b>he <b>padl</b>ock/HTTPS <b>wo</b>rk.

**AWS Certificate Manager (ACM)** <b>iss</b>ues <b>a</b>nd <b>mana</b>ges <b>certif</b>icates <b>f</b>or <b>y</b>ou:
- **Free public TLS certificates**. <b>Owner</b>ship <b>i</b>s <b>pro</b>ven <b>b</b>y <b>Dom</b>ain <b>Na</b>me <b>Sys</b>tem (DNS) <b>o</b>r <b>ema</b>il <b>valid</b>ation; **DNS validation enables automatic renewal**.
- <b>Y</b>ou <b>c</b>an **import** <b>thi</b>rd-<b>par</b>ty <b>certif</b>icates (<b>b</b>ut <b>th</b>ey **do not auto-renew**).
- <b>Depl</b>oys <b>t</b>o **ALB/NLB, CloudFront (the certificate must be in us-east-1), API Gateway custom domains**, <b>A</b>pp <b>Run</b>ner, <b>Ampl</b>ify, <b>Cogn</b>ito <b>cus</b>tom <b>doma</b>ins.
- <b>Pub</b>lic ACM <b>certif</b>icates <b>gener</b>ally <b>can</b>not <b>b</b>e <b>expo</b>rted (<b>t</b>he <b>pa</b>id **exportable public certificates** <b>opt</b>ion <b>i</b>s <b>t</b>he <b>excep</b>tion). <b>Exp</b>iry <b>sho</b>ws <b>u</b>p <b>a</b>s EventBridge/<b>Hea</b>lth <b>eve</b>nts <b>a</b>nd <b>t</b>he `DaysToExpiry` <b>met</b>ric.

**AWS Private CA** <b>ru</b>ns <b>yo</b>ur **own private certificate authority** (<b>ro</b>ot <b>a</b>nd <b>subord</b>inate <b>hiera</b>rchy) <b>f</b>or **internal** <b>u</b>se: <b>micros</b>ervice TLS, <b>serv</b>ice <b>me</b>sh, **mutual TLS client certificates**, IoT <b>devi</b>ces, <b>co</b>de <b>sign</b>ing. <b>Iss</b>ue <b>priv</b>ate <b>cer</b>ts <b>thro</b>ugh ACM (<b>mana</b>ged <b>rene</b>wal) <b>o</b>r <b>dire</b>ctly <b>thro</b>ugh <b>t</b>he <b>Priv</b>ate CA API (<b>expor</b>table; <b>y</b>ou <b>han</b>dle <b>rene</b>wal). <b>A</b> **short-lived certificate mode** <b>giv</b>es <b>chea</b>per <b>sho</b>rt-<b>vali</b>dity <b>cer</b>ts. <b>Revoc</b>ation <b>us</b>es <b>a</b> <b>Certif</b>icate <b>Revoc</b>ation <b>Li</b>st (CRL) <b>o</b>r <b>Onl</b>ine <b>Certif</b>icate <b>Sta</b>tus <b>Prot</b>ocol (OCSP). CAs <b>c</b>an <b>b</b>e <b>sha</b>red <b>wi</b>th <b>Reso</b>urce <b>Acc</b>ess <b>Mana</b>ger (RAM).

**Choosing.** <b>Pub</b>lic <b>webs</b>ite/API → **ACM public cert**. <b>Inte</b>rnal-<b>on</b>ly <b>serv</b>ices <b>o</b>r <b>cli</b>ent <b>certif</b>icates → **Private CA**.

**Exam traps**
- "HTTPS <b>f</b>or <b>a</b> <b>cus</b>tom API <b>Gate</b>way <b>dom</b>ain" → **ACM cert** (<b>Regi</b>onal <b>i</b>n <b>t</b>he API's <b>Reg</b>ion; <b>f</b>or <b>ed</b>ge-<b>optim</b>ized, <b>i</b>n <b>u</b>s-<b>ea</b>st-1).
- "<b>Inte</b>rnal <b>serv</b>ices <b>ne</b>ed <b>certif</b>icates <b>fr</b>om <b>o</b>ur <b>o</b>wn CA, <b>wi</b>th mTLS" → **AWS Private CA**.
- "CloudFront <b>cus</b>tom <b>dom</b>ain <b>certif</b>icate" → <b>mu</b>st <b>b</b>e <b>i</b>n **us-east-1**.

### Client-side vs server-side encryption (skill 2.2.3) `[also: SAA]`

**The difference.** <b>Wi</b>th **server-side** <b>encry</b>ption <b>y</b>ou <b>se</b>nd <b>plain</b>text (<b>ov</b>er TLS) <b>a</b>nd <b>t</b>he AWS <b>serv</b>ice <b>encr</b>ypts <b>i</b>t <b>bef</b>ore <b>stor</b>ing, <b>a</b>nd <b>decr</b>ypts <b>i</b>t <b>wh</b>en <b>y</b>ou <b>re</b>ad. <b>Wi</b>th **client-side** <b>encry</b>ption **your application encrypts first**, <b>s</b>o AWS <b>on</b>ly <b>ev</b>er <b>sto</b>res <b>ciphe</b>rtext <b>a</b>nd <b>nev</b>er <b>se</b>es <b>t</b>he <b>plain</b>text <b>o</b>r (<b>usua</b>lly) <b>t</b>he <b>k</b>ey.

| | <b>Ser</b>ver-<b>si</b>de <b>encry</b>ption | <b>Cli</b>ent-<b>si</b>de <b>encry</b>ption |
|---|---|---|
| <b>W</b>ho <b>encr</b>ypts | <b>T</b>he AWS <b>serv</b>ice <b>aft</b>er <b>recei</b>ving <b>da</b>ta | <b>Yo</b>ur <b>applic</b>ation <b>bef</b>ore <b>send</b>ing |
| <b>Serv</b>ice <b>se</b>es <b>plain</b>text | <b>Y</b>es (<b>brie</b>fly, <b>i</b>n <b>mem</b>ory) | **No** |
| <b>Eff</b>ort | <b>Configu</b>ration <b>on</b>ly | <b>Co</b>de + <b>k</b>ey <b>hand</b>ling |
| <b>Too</b>ls | SSE-S3, SSE-KMS, DSSE-KMS, SSE-<b>C</b>, DynamoDB/RDS <b>encry</b>ption | **AWS Encryption SDK**, **Amazon S3 Encryption Client**, **AWS Database Encryption SDK** (DynamoDB <b>it</b>em <b>attri</b>bute-<b>lev</b>el <b>encry</b>ption <b>a</b>nd <b>sign</b>ing) |
| <b>Wh</b>en | <b>Defa</b>ult; <b>compl</b>iance <b>satis</b>fied <b>b</b>y <b>encry</b>ption <b>a</b>t <b>re</b>st | <b>Da</b>ta <b>mu</b>st <b>b</b>e <b>prote</b>cted <b>fr</b>om <b>t</b>he <b>stor</b>age <b>serv</b>ice/<b>adm</b>ins, <b>e</b>nd-<b>t</b>o-<b>e</b>nd, <b>fie</b>ld-<b>lev</b>el <b>prote</b>ction |

- **SSE-C**: <b>y</b>ou <b>sup</b>ply <b>t</b>he <b>k</b>ey <b>wi</b>th <b>eve</b>ry <b>requ</b>est <b>ov</b>er HTTPS; S3 <b>do</b>es <b>n</b>ot <b>sto</b>re <b>i</b>t; <b>y</b>ou <b>man</b>age <b>ke</b>ys (<b>lo</b>se <b>t</b>he <b>k</b>ey = <b>lo</b>se <b>t</b>he <b>da</b>ta).
- **CloudFront field-level encryption**: <b>encr</b>ypts <b>spec</b>ific <b>fo</b>rm <b>fie</b>lds <b>a</b>t <b>t</b>he <b>ed</b>ge <b>wi</b>th <b>a</b> <b>pub</b>lic <b>k</b>ey <b>s</b>o <b>on</b>ly <b>a</b> <b>back</b>end <b>hold</b>ing <b>t</b>he <b>priv</b>ate <b>k</b>ey <b>c</b>an <b>re</b>ad <b>th</b>em.

**Exam traps**
- "<b>Da</b>ta <b>mu</b>st <b>b</b>e <b>encry</b>pted <b>bef</b>ore <b>leav</b>ing <b>t</b>he <b>a</b>pp; AWS <b>mu</b>st <b>nev</b>er <b>s</b>ee <b>plain</b>text" → **client-side (Encryption SDK with KMS)**.
- "<b>Encr</b>ypt <b>spec</b>ific DynamoDB <b>attri</b>butes" → **Database Encryption SDK**.
- "<b>Ju</b>st <b>me</b>et <b>a</b>n <b>a</b>t-<b>re</b>st <b>compl</b>iance <b>requir</b>ement" → <b>ser</b>ver-<b>si</b>de <b>i</b>s <b>eno</b>ugh.

### Using encryption keys: AWS KMS APIs (skill 2.2.4) `[also: DOP, SAA]`

**What KMS is.** AWS <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice <b>i</b>s <b>a</b> <b>mana</b>ged, <b>tam</b>per-<b>resis</b>tant <b>vau</b>lt <b>th</b>at <b>crea</b>tes <b>a</b>nd <b>prot</b>ects <b>encry</b>ption <b>ke</b>ys. <b>T</b>he <b>k</b>ey <b>mate</b>rial **never leaves KMS in plaintext**; <b>y</b>ou <b>a</b>sk KMS <b>t</b>o <b>encr</b>ypt/<b>decr</b>ypt <b>f</b>or <b>y</b>ou (<b>wi</b>th IAM <b>a</b>nd <b>t</b>he <b>k</b>ey's <b>o</b>wn <b>pol</b>icy <b>deci</b>ding <b>w</b>ho <b>m</b>ay <b>a</b>sk) <b>a</b>nd <b>eve</b>ry <b>u</b>se <b>i</b>s <b>log</b>ged <b>i</b>n CloudTrail.

**Key concepts.**
- <b>K</b>ey <b>typ</b>es <b>b</b>y <b>own</b>er: **customer managed** (<b>y</b>ou <b>cont</b>rol <b>pol</b>icy, <b>rota</b>tion, <b>dele</b>tion), **AWS managed** (<b>crea</b>ted <b>f</b>or <b>y</b>ou <b>p</b>er <b>serv</b>ice), **AWS owned** (<b>invis</b>ible, <b>sha</b>red).
- <b>K</b>ey <b>typ</b>es <b>b</b>y <b>ma</b>th: **symmetric** (AES-256-GCM, <b>t</b>he <b>defa</b>ult), **asymmetric** (RSA / <b>Elli</b>ptic <b>Cur</b>ve <b>Crypto</b>graphy [ECC], <b>f</b>or <b>encr</b>ypt/<b>decr</b>ypt <b>o</b>r **sign/verify**), **Hash-based Message Authentication Code (HMAC)** <b>ke</b>ys (<b>gene</b>rate/<b>ver</b>ify <b>a</b> MAC).
- <b>Acc</b>ess <b>cont</b>rol: <b>t</b>he **key policy** (<b>manda</b>tory, <b>t</b>he <b>ma</b>in <b>autho</b>rity) + IAM <b>poli</b>cies + **grants** (<b>tempo</b>rary <b>deleg</b>ated <b>permis</b>sions).
- **Aliases** (`alias/app-key`) <b>gi</b>ve <b>frie</b>ndly <b>nam</b>es. **Automatic rotation** (<b>cust</b>omer <b>mana</b>ged <b>symme</b>tric <b>ke</b>ys): <b>t</b>he <b>k</b>ey ID <b>sta</b>ys <b>t</b>he <b>sa</b>me, <b>n</b>ew <b>k</b>ey <b>mate</b>rial <b>i</b>s <b>us</b>ed, <b>o</b>ld <b>mate</b>rial <b>i</b>s <b>ke</b>pt <b>t</b>o <b>decr</b>ypt <b>o</b>ld <b>da</b>ta. **Multi-Region keys** <b>all</b>ow <b>t</b>he <b>sa</b>me <b>k</b>ey <b>i</b>n <b>seve</b>ral <b>Regi</b>ons.

**The core APIs.**
- **`Encrypt`**: <b>encr</b>ypts <b>u</b>p <b>t</b>o **4 KB** <b>dire</b>ctly (<b>a</b> <b>pass</b>word, <b>o</b>r <b>a</b> <b>da</b>ta <b>k</b>ey).
- **`Decrypt`**: <b>decr</b>ypts <b>ciphe</b>rtext (<b>symme</b>tric <b>ciphe</b>rtext <b>emb</b>eds <b>t</b>he <b>k</b>ey ID, <b>s</b>o `KeyId` <b>i</b>s <b>opti</b>onal).
- **`GenerateDataKey`**: <b>retu</b>rns <b>a</b> **plaintext data key plus the same key encrypted**. <b>Th</b>is <b>enab</b>les **envelope encryption**, <b>t</b>he <b>patt</b>ern <b>f</b>or <b>lar</b>ge <b>da</b>ta (<b>expla</b>ined <b>ne</b>xt).
- **`GenerateDataKeyWithoutPlaintext`**: <b>retu</b>rns <b>on</b>ly <b>t</b>he <b>encry</b>pted <b>da</b>ta <b>k</b>ey (<b>f</b>or <b>a</b> <b>compo</b>nent <b>th</b>at <b>wi</b>ll <b>encr</b>ypt <b>lat</b>er).
- **`ReEncrypt`**: <b>swit</b>ches <b>ciphe</b>rtext <b>t</b>o <b>a</b> <b>diffe</b>rent KMS <b>k</b>ey <b>with</b>out <b>expo</b>sing <b>plain</b>text <b>t</b>o <b>yo</b>ur <b>co</b>de.
- <b>Al</b>so `Sign`/`Verify`, `GenerateMac`/`VerifyMac`, `GenerateRandom`, `CreateGrant`, `DescribeKey`.

**Envelope encryption (why).** KMS <b>c</b>an <b>on</b>ly <b>encr</b>ypt 4 KB <b>p</b>er <b>ca</b>ll <b>a</b>nd <b>send</b>ing <b>b</b>ig <b>fil</b>es <b>t</b>o KMS <b>wou</b>ld <b>b</b>e <b>sl</b>ow. <b>Inst</b>ead: (1) <b>ca</b>ll `GenerateDataKey` → <b>g</b>et <b>a</b> <b>plain</b>text **data key** <b>a</b>nd <b>a</b>n **encrypted copy**; (2) <b>encr</b>ypt <b>yo</b>ur <b>lar</b>ge <b>da</b>ta **locally** <b>wi</b>th <b>t</b>he <b>plain</b>text <b>k</b>ey (AES-GCM); (3) **throw away the plaintext key** <b>fr</b>om <b>mem</b>ory; (4) <b>sto</b>re <b>t</b>he <b>encry</b>pted <b>da</b>ta <b>k</b>ey <b>ne</b>xt <b>t</b>o <b>t</b>he <b>encry</b>pted <b>da</b>ta. <b>T</b>o <b>decr</b>ypt: <b>ca</b>ll KMS `Decrypt` <b>o</b>n <b>t</b>he <b>encry</b>pted <b>da</b>ta <b>k</b>ey, <b>th</b>en <b>decr</b>ypt <b>t</b>he <b>da</b>ta <b>loca</b>lly. <b>Li</b>ke <b>keep</b>ing <b>t</b>he <b>b</b>ig <b>sa</b>fe's <b>combin</b>ation <b>i</b>n <b>a</b> <b>sma</b>ll <b>lock</b>box <b>th</b>at <b>on</b>ly <b>t</b>he <b>ba</b>nk <b>c</b>an <b>op</b>en.

**Encryption context.** <b>N</b>on-<b>sec</b>ret <b>k</b>ey-<b>val</b>ue <b>pai</b>rs <b>bou</b>nd <b>t</b>o <b>t</b>he <b>ciphe</b>rtext <b>a</b>s **additional authenticated data**. <b>T</b>he <b>sa</b>me <b>cont</b>ext <b>mu</b>st <b>b</b>e <b>supp</b>lied <b>o</b>n <b>decr</b>ypt <b>o</b>r <b>i</b>t <b>fai</b>ls. <b>I</b>t <b>i</b>s <b>log</b>ged <b>i</b>n CloudTrail <b>a</b>nd <b>usa</b>ble <b>i</b>n <b>pol</b>icy <b>condi</b>tions (<b>e</b>.<b>g</b>. `kms:EncryptionContext:tenant`), <b>whi</b>ch <b>mak</b>es <b>i</b>t <b>go</b>od <b>f</b>or <b>bind</b>ing <b>da</b>ta <b>t</b>o <b>a</b> <b>ten</b>ant.

**AWS Encryption SDK.** <b>A</b> <b>cli</b>ent <b>libr</b>ary <b>th</b>at <b>imple</b>ments <b>enve</b>lope <b>encry</b>ption <b>wi</b>th <b>be</b>st <b>pract</b>ices: **data key caching** (<b>few</b>er KMS <b>cal</b>ls), <b>mul</b>ti-<b>k</b>ey <b>keyr</b>ings, <b>encry</b>ption <b>cont</b>ext, <b>stan</b>dard <b>mess</b>age <b>for</b>mat.

**Quotas.** KMS <b>lim</b>its <b>cryptog</b>raphic <b>requ</b>ests <b>p</b>er <b>acco</b>unt <b>p</b>er <b>Reg</b>ion (<b>sha</b>red <b>acr</b>oss <b>call</b>ers; <b>roug</b>hly 5,500–100,000 <b>p</b>er <b>sec</b>ond <b>depen</b>ding <b>o</b>n <b>Reg</b>ion <b>a</b>nd <b>k</b>ey <b>ty</b>pe). <b>Ov</b>er <b>t</b>he <b>lim</b>it → `ThrottlingException`. <b>F</b>ix <b>wi</b>th **data key caching**, S3 <b>Buc</b>ket <b>Ke</b>ys, <b>a</b> <b>quo</b>ta <b>incr</b>ease, <b>o</b>r <b>back</b>off.

**Exam traps**
- "<b>Encr</b>ypt <b>a</b> 50 MB <b>fi</b>le <b>wi</b>th KMS" → **`GenerateDataKey` envelope encryption** (`Encrypt` <b>i</b>s <b>limi</b>ted <b>t</b>o 4 KB).
- "<b>T</b>oo <b>ma</b>ny KMS <b>cal</b>ls / <b>throt</b>tling" → **data key caching**.
- "<b>Cha</b>nge <b>t</b>he <b>k</b>ey <b>prote</b>cting <b>sto</b>red <b>ciphe</b>rtext" → **`ReEncrypt`**.
- "<b>Bi</b>nd <b>ciphe</b>rtext <b>t</b>o <b>a</b> <b>ten</b>ant" → **encryption context**.

### Generating certificates and SSH keys for development (skill 2.2.5)

**SSH keys.** **Secure Shell (SSH)** <b>i</b>s <b>h</b>ow <b>y</b>ou <b>l</b>og <b>i</b>n <b>t</b>o <b>a</b> <b>rem</b>ote <b>Lin</b>ux <b>ser</b>ver. <b>I</b>t <b>us</b>es <b>a</b> <b>k</b>ey <b>pa</b>ir: <b>t</b>he <b>ser</b>ver <b>hol</b>ds <b>yo</b>ur **public** <b>k</b>ey; <b>y</b>ou <b>ke</b>ep <b>t</b>he **private** <b>k</b>ey <b>a</b>nd <b>pro</b>ve <b>y</b>ou <b>o</b>wn <b>i</b>t.
- <b>Gene</b>rate <b>o</b>ne <b>wi</b>th `ssh-keygen -t ed25519` (<b>o</b>r <b>Riv</b>est–<b>Sha</b>mir–<b>Adle</b>man [RSA] 4096). <b>O</b>r <b>u</b>se **EC2 key pairs**: `aws ec2 create-key-pair` <b>retu</b>rns <b>t</b>he <b>priv</b>ate <b>k</b>ey **once**; `import-key-pair` <b>uplo</b>ads <b>yo</b>ur <b>o</b>wn <b>pub</b>lic <b>k</b>ey (RSA <b>o</b>r ED25519).
- <b>Ke</b>ep <b>priv</b>ate <b>ke</b>ys <b>o</b>ut <b>o</b>f <b>rep</b>os; `chmod 400` <b>t</b>he <b>fi</b>le. <b>Pre</b>fer **Session Manager** <b>o</b>r **EC2 Instance Connect** (<b>pus</b>hes <b>a</b> <b>tempo</b>rary <b>pub</b>lic <b>k</b>ey <b>val</b>id 60 <b>s</b>) <b>s</b>o <b>nob</b>ody <b>h</b>as <b>t</b>o <b>distr</b>ibute <b>lo</b>ng-<b>liv</b>ed SSH <b>ke</b>ys.

**Development certificates.**
- <b>A</b> **self-signed** <b>certif</b>icate <b>i</b>s <b>o</b>ne <b>y</b>ou <b>si</b>gn <b>your</b>self (<b>brow</b>sers <b>wi</b>ll <b>wa</b>rn) <b>whi</b>ch <b>i</b>s <b>fi</b>ne <b>f</b>or <b>loc</b>al HTTPS <b>tes</b>ts: `openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 -subj "/CN=localhost"`.
- <b>T</b>o <b>g</b>et <b>a</b> <b>certif</b>icate <b>sig</b>ned <b>b</b>y <b>a</b> <b>re</b>al CA, <b>cre</b>ate <b>a</b> **Certificate Signing Request (CSR)** <b>wi</b>th `openssl req -new` <b>a</b>nd <b>se</b>nd <b>i</b>t <b>t</b>o <b>t</b>he CA.
- <b>F</b>or <b>reali</b>stic <b>inte</b>rnal TLS/mTLS <b>test</b>ing <b>u</b>se <b>a</b> <b>d</b>ev CA <b>fr</b>om **AWS Private CA**. <b>Impor</b>ting <b>se</b>lf-<b>sig</b>ned <b>cer</b>ts <b>in</b>to ACM <b>i</b>s <b>f</b>or <b>test</b>ing <b>on</b>ly (<b>a</b>n ALB <b>r</b>e-<b>encry</b>pting <b>t</b>o <b>targ</b>ets <b>acce</b>pts <b>se</b>lf-<b>sig</b>ned <b>tar</b>get <b>cer</b>ts).
- **Git credentials**: HTTPS <b>G</b>it <b>creden</b>tials <b>o</b>r SSH <b>pub</b>lic <b>ke</b>ys <b>uplo</b>aded <b>t</b>o IAM <b>use</b>rs (<b>leg</b>acy CodeCommit <b>sty</b>le).

**Exam traps**
- "<b>Loc</b>al HTTPS <b>f</b>or <b>test</b>ing" → **self-signed cert with OpenSSL**.
- "<b>Avo</b>id <b>distri</b>buting SSH <b>ke</b>ys" → **EC2 Instance Connect / Session Manager**.

### Sensitive data: identify, mask, limit access (skill 2.2.6)

**What it is.** **Sensitive data** <b>incl</b>udes **PII** (<b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation: <b>nam</b>es, <b>ema</b>ils, <b>pho</b>ne <b>numb</b>ers, ID <b>numb</b>ers, <b>ca</b>rd <b>numb</b>ers) <b>a</b>nd **PHI** (<b>Prote</b>cted <b>Hea</b>lth <b>Inform</b>ation). **Masking/redaction** <b>repl</b>aces <b>i</b>t <b>wi</b>th <b>placeh</b>olders (<b>li</b>ke `***` <b>o</b>r `{EMAIL}`) <b>s</b>o <b>syst</b>ems <b>a</b>nd <b>peo</b>ple <b>th</b>at <b>d</b>o <b>n</b>ot <b>ne</b>ed <b>i</b>t <b>can</b>not <b>s</b>ee <b>i</b>t. <b>T</b>he <b>wo</b>rk <b>h</b>as <b>thr</b>ee <b>ste</b>ps: <b>fi</b>nd <b>i</b>t, <b>hi</b>de <b>i</b>t, <b>rest</b>rict <b>w</b>ho <b>c</b>an <b>s</b>ee <b>t</b>he <b>re</b>st.

**Identify.**
- **Amazon Macie**: <b>disco</b>vers PII <b>i</b>n S3 <b>buck</b>ets.
- **Amazon Comprehend** PII <b>detec</b>tion (`DetectPiiEntities`, <b>wi</b>th <b>redac</b>tion) <b>f</b>or <b>te</b>xt.
- **Bedrock Guardrails** <b>sensi</b>tive-<b>inform</b>ation <b>filt</b>ers.
- **CloudWatch Logs data protection**: <b>mana</b>ged <b>da</b>ta <b>identi</b>fiers <b>f</b>or PII, <b>creden</b>tials <b>a</b>nd <b>finan</b>cial <b>da</b>ta, <b>pl</b>us <b>cus</b>tom <b>identi</b>fiers.

**Mask / redact.**
- **CloudWatch Logs data protection policies** <b>automat</b>ically **mask** <b>sensi</b>tive <b>da</b>ta <b>i</b>n <b>l</b>og <b>eve</b>nts; <b>on</b>ly <b>princ</b>ipals <b>wi</b>th `logs:Unmask` <b>s</b>ee <b>t</b>he <b>orig</b>inal; <b>find</b>ings <b>c</b>an <b>b</b>e <b>audi</b>ted.
- **SNS message data protection**: <b>det</b>ect, <b>ma</b>sk, <b>de</b>ny <b>o</b>r <b>aud</b>it PII <b>i</b>n <b>mess</b>ages.
- **S3 Object Lambda**: <b>a</b> <b>Lam</b>bda <b>reda</b>cts PII <b>o</b>n <b>t</b>he <b>f</b>ly <b>wh</b>en <b>a</b>n <b>obj</b>ect <b>i</b>s <b>re</b>ad, <b>s</b>o <b>diffe</b>rent <b>read</b>ers <b>g</b>et <b>diffe</b>rent <b>vie</b>ws.
- **Bedrock Guardrails**: <b>blo</b>ck <b>o</b>r **mask** PII <b>i</b>n <b>prom</b>pts <b>a</b>nd <b>respo</b>nses (<b>Ta</b>sk 2.3).
- **In your app**: <b>nev</b>er <b>l</b>og <b>fu</b>ll <b>payl</b>oads; <b>ma</b>sk <b>fie</b>lds <b>bef</b>ore <b>logg</b>ing (<b>Power</b>tools <b>da</b>ta <b>mask</b>ing <b>util</b>ity); <b>tokeni</b>zation (<b>sw</b>ap <b>re</b>al <b>val</b>ues <b>f</b>or <b>ran</b>dom <b>tok</b>ens).

**Limit access.** <b>Lea</b>st-<b>privi</b>lege IAM, `dynamodb:Attributes` <b>condi</b>tions, <b>sepa</b>rate <b>tab</b>les/<b>buck</b>ets <b>f</b>or <b>sensi</b>tive <b>da</b>ta, KMS <b>k</b>ey <b>poli</b>cies <b>th</b>at <b>on</b>ly <b>l</b>et <b>spec</b>ific <b>rol</b>es <b>decr</b>ypt (`kms:ViaService`), <b>cli</b>ent-<b>si</b>de/<b>attri</b>bute-<b>lev</b>el <b>encry</b>ption, <b>a</b>nd **Lake Formation** <b>col</b>umn/<b>r</b>ow <b>filt</b>ers <b>f</b>or <b>analy</b>tics.

**PHI and the Health Insurance Portability and Accountability Act (HIPAA).** <b>U</b>se HIPAA-<b>elig</b>ible <b>serv</b>ices, <b>encr</b>ypt, <b>aud</b>it <b>wi</b>th CloudTrail, <b>a</b>nd <b>si</b>gn <b>t</b>he <b>Busi</b>ness <b>Assoc</b>iate <b>Adde</b>ndum (BAA) <b>thro</b>ugh AWS <b>Arti</b>fact.

**Exam traps**
- "<b>Cre</b>dit <b>ca</b>rd <b>numb</b>ers <b>app</b>ear <b>i</b>n <b>applic</b>ation <b>lo</b>gs" → **CloudWatch Logs data protection policy** (<b>a</b>nd <b>f</b>ix <b>t</b>he <b>logg</b>ing).
- "<b>Ret</b>urn <b>docum</b>ents <b>wi</b>th PII <b>remo</b>ved <b>t</b>o <b>so</b>me <b>use</b>rs" → **S3 Object Lambda**.
- "<b>Det</b>ect PII <b>i</b>n <b>fr</b>ee <b>te</b>xt" → **Comprehend** / <b>Guard</b>rails.
- "<b>Fi</b>nd PII <b>sitt</b>ing <b>i</b>n S3 <b>buck</b>ets" → **Macie**.

### Secret management (skill 2.2.7) `[also: DOP, SAA]`

**What it is.** <b>A</b> **secret** <b>i</b>s <b>a</b> <b>crede</b>ntial <b>yo</b>ur <b>a</b>pp <b>nee</b>ds (<b>data</b>base <b>pass</b>word, API <b>k</b>ey, OAuth <b>tok</b>en). <b>Ha</b>rd-<b>cod</b>ing <b>i</b>t <b>i</b>n <b>sou</b>rce <b>co</b>de, <b>conta</b>iner <b>ima</b>ges <b>o</b>r <b>pla</b>in <b>enviro</b>nment <b>varia</b>bles <b>lea</b>ks <b>i</b>t <b>t</b>o <b>ever</b>yone <b>w</b>ho <b>se</b>es <b>t</b>he <b>co</b>de. <b>A</b> **secret manager** <b>sto</b>res <b>secr</b>ets <b>encry</b>pted, <b>cont</b>rols <b>w</b>ho <b>c</b>an <b>re</b>ad <b>th</b>em, <b>a</b>nd <b>le</b>ts <b>t</b>he <b>a</b>pp <b>fet</b>ch <b>th</b>em <b>a</b>t <b>r</b>un <b>ti</b>me.

**AWS Secrets Manager** (<b>purp</b>ose-<b>bui</b>lt <b>f</b>or <b>secr</b>ets):
- **Automatic rotation** <b>o</b>n <b>a</b> <b>sche</b>dule (<b>mana</b>ged <b>rota</b>tion, <b>o</b>r <b>a</b> <b>Lam</b>bda <b>rota</b>tion <b>func</b>tion; <b>rea</b>dy <b>templ</b>ates <b>f</b>or RDS/<b>Aur</b>ora/<b>Reds</b>hift/DocumentDB), <b>s</b>o <b>t</b>he <b>pass</b>word <b>chan</b>ges <b>with</b>out <b>redepl</b>oying <b>t</b>he <b>a</b>pp.
- **Versions with staging labels**: `AWSCURRENT` (<b>i</b>n <b>u</b>se), `AWSPENDING` (<b>bei</b>ng <b>rota</b>ted <b>i</b>n), `AWSPREVIOUS`.
- KMS <b>encry</b>ption, <b>reso</b>urce <b>poli</b>cies, **cross-Region replication**, **RDS-managed master credentials**, <b>a</b>nd `GenerateRandomPassword`.
- <b>Re</b>ad <b>wi</b>th `GetSecretValue`. <b>Cal</b>ls <b>co</b>st <b>mon</b>ey <b>a</b>nd <b>a</b>dd <b>late</b>ncy, <b>s</b>o **cache** <b>th</b>em <b>wi</b>th <b>t</b>he <b>cli</b>ent-<b>si</b>de <b>cach</b>ing <b>libra</b>ries <b>o</b>r <b>t</b>he **Parameters and Secrets Lambda Extension**.
- ECS/EKS <b>injec</b>tion: <b>t</b>he <b>ta</b>sk <b>defin</b>ition's `secrets` <b>sect</b>ion <b>tur</b>ns <b>secr</b>ets <b>in</b>to <b>enviro</b>nment <b>varia</b>bles <b>a</b>t <b>sta</b>rt; <b>t</b>he **execution role** <b>nee</b>ds `secretsmanager:GetSecretValue`. CloudFormation <b>dyna</b>mic <b>refer</b>ences: `{{resolve:secretsmanager:...}}`.

**Systems Manager Parameter Store**:
- <b>Param</b>eter <b>typ</b>es `String`, `StringList`, <b>a</b>nd **`SecureString`** (<b>encry</b>pted <b>wi</b>th KMS). <b>Stan</b>dard <b>ti</b>er <b>i</b>s <b>fr</b>ee (4 KB); <b>adva</b>nced <b>ti</b>er (8 KB, <b>param</b>eter <b>poli</b>cies).
- <b>Hierar</b>chies <b>li</b>ke `/app/prod/db-host`, <b>fetc</b>hed <b>wi</b>th `GetParametersByPath`; <b>vers</b>ions <b>a</b>nd <b>lab</b>els. **No automatic rotation.** <b>I</b>t <b>c</b>an <b>al</b>so <b>refer</b>ence <b>Secr</b>ets <b>Mana</b>ger <b>secr</b>ets.

**Choosing.**

| <b>Ne</b>ed | <b>Pi</b>ck |
|---|---|
| <b>Autom</b>atic <b>rota</b>tion, <b>cro</b>ss-<b>acco</b>unt <b>shar</b>ing, <b>replic</b>ation | **Secrets Manager** |
| <b>Configu</b>ration <b>val</b>ues <b>a</b>nd <b>sim</b>ple <b>secr</b>ets, <b>co</b>st-<b>sensi</b>tive | **Parameter Store** |

**Never**: <b>ha</b>rd-<b>co</b>de <b>secr</b>ets <b>o</b>r <b>p</b>ut <b>th</b>em <b>i</b>n <b>pla</b>in <b>enviro</b>nment <b>varia</b>bles, <b>G</b>it, <b>Ama</b>zon <b>Mach</b>ine <b>Ima</b>ges (AMIs), <b>lo</b>gs <b>o</b>r <b>Doc</b>ker <b>ima</b>ges.

**Exam traps**
- "<b>Data</b>base <b>pass</b>word <b>mu</b>st <b>rot</b>ate <b>automat</b>ically <b>with</b>out <b>a</b>pp <b>chan</b>ges" → **Secrets Manager rotation** + <b>a</b>pp <b>fetc</b>hes `AWSCURRENT` (<b>cac</b>hed).
- "<b>Red</b>uce <b>late</b>ncy/<b>co</b>st <b>o</b>f <b>fetc</b>hing <b>secr</b>ets <b>i</b>n <b>Lam</b>bda" → **extension cache**.
- "ECS <b>ta</b>sk <b>nee</b>ds <b>a</b> DB <b>pass</b>word <b>a</b>s <b>a</b>n <b>e</b>nv <b>v</b>ar" → <b>ta</b>sk <b>defin</b>ition **`secrets`** <b>fr</b>om <b>Secr</b>ets <b>Mana</b>ger/<b>Param</b>eter <b>Sto</b>re.

---

## Task 2.3: AI service security risks

**Why AI needs its own security thinking.** <b>A</b>n AI <b>mod</b>el <b>tak</b>es <b>fr</b>ee-<b>fo</b>rm <b>te</b>xt <b>a</b>nd <b>retu</b>rns <b>fr</b>ee-<b>fo</b>rm <b>te</b>xt. <b>Th</b>at <b>crea</b>tes <b>n</b>ew <b>ris</b>ks: <b>use</b>rs <b>c</b>an <b>t</b>ry <b>t</b>o **trick** <b>i</b>t (<b>pro</b>mpt <b>injec</b>tion), <b>i</b>t <b>c</b>an **leak** <b>sensi</b>tive <b>da</b>ta <b>i</b>t <b>w</b>as <b>giv</b>en, <b>i</b>t <b>c</b>an <b>prod</b>uce <b>harm</b>ful <b>o</b>r <b>o</b>ff-<b>top</b>ic <b>answ</b>ers, <b>a</b>nd <b>a</b>n **agent** <b>th</b>at <b>c</b>an <b>ta</b>ke <b>acti</b>ons <b>c</b>an <b>d</b>o <b>re</b>al <b>dam</b>age <b>i</b>f <b>mis</b>led. <b>T</b>he <b>cont</b>rols <b>bel</b>ow <b>m</b>ap <b>on</b>to <b>tho</b>se <b>ris</b>ks.

### Requesting and managing access to AI services (skill 2.3.1) `[also: AIP]`

**Model access.** <b>Bedr</b>ock <b>serve</b>rless <b>mod</b>els <b>a</b>re <b>cal</b>led <b>und</b>er IAM <b>cont</b>rol. <b>So</b>me <b>thi</b>rd-<b>par</b>ty <b>mod</b>els <b>requ</b>ire <b>y</b>ou <b>t</b>o <b>acc</b>ept <b>t</b>he <b>prov</b>ider's **End User License Agreement (EULA)/terms** (<b>thro</b>ugh <b>a</b>n AWS <b>Market</b>place <b>subscr</b>iption) <b>t</b>he <b>fir</b>st <b>ti</b>me. <b>Acc</b>ess <b>c</b>an <b>b</b>e <b>gove</b>rned <b>centr</b>ally: <b>a</b>n **allow-list of models** <b>usi</b>ng **SCPs / IAM conditions** <b>o</b>n <b>mod</b>el ARNs, <b>f</b>or <b>exam</b>ple <b>de</b>ny `bedrock:InvokeModel` <b>exc</b>ept <b>f</b>or <b>appr</b>oved `foundation-model/...` ARNs.

**IAM for AI.** <b>Gra</b>nt <b>lea</b>st-<b>privi</b>lege <b>acti</b>ons: `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`, `bedrock:Converse`, `bedrock:ApplyGuardrail`, `bedrock:Retrieve`, `bedrock:InvokeAgent`. <b>Sco</b>pe <b>reso</b>urce ARNs <b>f</b>or **foundation models, inference profiles, guardrails, knowledge bases and agents**. <b>A</b> <b>condi</b>tion <b>k</b>ey <b>su</b>ch <b>a</b>s `bedrock:GuardrailIdentifier` <b>c</b>an **require a specific guardrail** <b>o</b>n <b>eve</b>ry <b>invoc</b>ation (<b>s</b>o <b>devel</b>opers <b>can</b>not <b>sk</b>ip <b>t</b>he <b>saf</b>ety <b>pol</b>icy).

**Quotas and cost control.** <b>Serv</b>ice <b>quo</b>tas <b>lim</b>it <b>tok</b>ens/<b>requ</b>ests <b>p</b>er <b>min</b>ute <b>p</b>er <b>mod</b>el; **application inference profiles** <b>wi</b>th <b>ta</b>gs <b>allo</b>cate <b>co</b>st; <b>Budg</b>ets <b>se</b>nd <b>ale</b>rts; <b>Provis</b>ioned <b>Throu</b>ghput <b>guara</b>ntees <b>capa</b>city.

**Agents and AgentCore access.** <b>Gi</b>ve <b>age</b>nts/<b>runt</b>imes <b>execu</b>tion <b>rol</b>es <b>sco</b>ped <b>t</b>o <b>ju</b>st <b>t</b>he <b>too</b>ls <b>th</b>ey <b>ne</b>ed. **AgentCore Identity** <b>hand</b>les **inbound auth** (<b>w</b>ho <b>m</b>ay <b>inv</b>oke <b>t</b>he <b>age</b>nt: IAM SigV4 <b>o</b>r OAuth/JWT <b>fr</b>om <b>Cogn</b>ito <b>o</b>r <b>oth</b>er IdPs) <b>a</b>nd **outbound credentials** (OAuth <b>tok</b>ens/API <b>ke</b>ys <b>sto</b>red <b>secu</b>rely <b>f</b>or <b>too</b>ls, <b>inclu</b>ding <b>us</b>er-<b>deleg</b>ated <b>acc</b>ess).

**Kiro.** <b>Authent</b>icates <b>thro</b>ugh AWS IAM <b>Iden</b>tity <b>Cen</b>ter <b>o</b>r <b>suppo</b>rted <b>iden</b>tity <b>provi</b>ders; <b>enter</b>prise <b>gover</b>nance <b>cont</b>rols <b>whi</b>ch <b>mod</b>els <b>a</b>nd MCP <b>serv</b>ers <b>a</b>re <b>allo</b>wed.

**Exam traps**
- "<b>On</b>ly <b>appr</b>oved <b>mod</b>els <b>m</b>ay <b>b</b>e <b>us</b>ed <b>acr</b>oss <b>t</b>he <b>organi</b>zation" → **SCP/IAM allow-list on model ARNs**.
- "<b>Eve</b>ry <b>invoc</b>ation <b>mu</b>st <b>u</b>se <b>t</b>he <b>comp</b>any <b>guard</b>rail" → **`bedrock:GuardrailIdentifier` condition**.

### Data privacy controls for AI services (skill 2.3.2) `[also: AIP, AIF]`

**The worry.** "<b>I</b>f <b>I</b> <b>se</b>nd <b>cust</b>omer <b>da</b>ta <b>t</b>o <b>a</b> <b>mod</b>el, <b>w</b>ho <b>se</b>es <b>i</b>t, <b>whe</b>re <b>do</b>es <b>i</b>t <b>tra</b>vel, <b>a</b>nd <b>do</b>es <b>i</b>t <b>tra</b>in <b>some</b>one <b>el</b>se's <b>mod</b>el?"

- **No training on your data**: <b>Ama</b>zon <b>Bedr</b>ock **does not use your prompts or completions to train AWS or third-party models** <b>a</b>nd <b>do</b>es <b>n</b>ot <b>sha</b>re <b>th</b>em <b>wi</b>th <b>mod</b>el <b>provi</b>ders; <b>provi</b>ders <b>can</b>not <b>acc</b>ess <b>t</b>he <b>deplo</b>yment <b>acco</b>unts; <b>da</b>ta <b>sta</b>ys <b>i</b>n <b>t</b>he <b>Reg</b>ion <b>y</b>ou <b>u</b>se (<b>unl</b>ess <b>y</b>ou <b>cho</b>ose <b>cro</b>ss-<b>Reg</b>ion <b>infer</b>ence <b>prof</b>iles, <b>whi</b>ch <b>rou</b>te <b>wit</b>hin <b>a</b> <b>geogr</b>aphy).
- **Private connectivity**: **interface VPC endpoints (AWS PrivateLink)** <b>f</b>or `bedrock-runtime`, `bedrock`, `bedrock-agent-runtime` <b>a</b>nd AgentCore <b>ma</b>ke <b>traf</b>fic <b>st</b>ay <b>o</b>n <b>t</b>he AWS <b>netw</b>ork <b>inst</b>ead <b>o</b>f <b>t</b>he <b>inte</b>rnet. **Endpoint policies** <b>rest</b>rict <b>whi</b>ch <b>mod</b>els/<b>acti</b>ons <b>c</b>an <b>b</b>e <b>cal</b>led <b>thro</b>ugh <b>t</b>he <b>endp</b>oint; <b>comb</b>ine <b>wi</b>th <b>t</b>he IAM <b>condi</b>tion `aws:SourceVpce`.
- **Encryption**: TLS <b>i</b>n <b>tran</b>sit; **customer managed KMS keys** <b>f</b>or <b>knowl</b>edge <b>bas</b>es, <b>age</b>nts, <b>cus</b>tom <b>mod</b>els, <b>mod</b>el <b>invoc</b>ation <b>lo</b>gs <b>a</b>nd <b>guard</b>rails.
- **Data minimization**: <b>se</b>nd <b>on</b>ly <b>t</b>he <b>fie</b>lds <b>nee</b>ded; <b>str</b>ip <b>o</b>r <b>red</b>act PII <b>fir</b>st (<b>Compr</b>ehend, <b>Guard</b>rails <b>sensi</b>tive-<b>inform</b>ation <b>filt</b>ers, <b>a</b>pp <b>log</b>ic); <b>ke</b>ep <b>retri</b>eval <b>da</b>ta <b>acc</b>ess-<b>contr</b>olled (<b>knowl</b>edge <b>ba</b>se **metadata filtering** <b>p</b>er <b>us</b>er/<b>ten</b>ant).
- **Other AI services**: <b>che</b>ck <b>ea</b>ch <b>serv</b>ice's <b>o</b>pt-<b>o</b>ut / <b>da</b>ta <b>u</b>se <b>pol</b>icy; <b>so</b>me AWS AI <b>serv</b>ices <b>m</b>ay <b>u</b>se <b>cont</b>ent <b>t</b>o <b>impr</b>ove <b>t</b>he <b>serv</b>ice <b>unl</b>ess <b>y</b>ou <b>o</b>pt <b>o</b>ut <b>thro</b>ugh **AI services opt-out policies** <b>i</b>n AWS <b>Organiz</b>ations.

**Exam traps**
- "<b>Cal</b>ls <b>t</b>o <b>Bedr</b>ock <b>mu</b>st <b>n</b>ot <b>lea</b>ve <b>t</b>he AWS <b>netw</b>ork" → **Bedrock interface VPC endpoint**.
- "<b>Ens</b>ure <b>o</b>ur <b>prom</b>pts <b>a</b>re <b>n</b>ot <b>us</b>ed <b>t</b>o <b>tra</b>in <b>mod</b>els" → **Bedrock does not train on customer data** (<b>a</b>nd <b>t</b>he <b>o</b>rg AI <b>o</b>pt-<b>o</b>ut <b>pol</b>icy <b>f</b>or <b>oth</b>er AI <b>serv</b>ices).

### Filtering model inputs and outputs: Amazon Bedrock Guardrails (skill 2.3.3) `[also: AIP]`

**What it is.** **Guardrails** <b>a</b>re <b>config</b>urable <b>saf</b>ety <b>filt</b>ers <b>th</b>at <b>insp</b>ect **what goes into** <b>a</b> <b>mod</b>el (<b>prom</b>pts) <b>a</b>nd **what comes out** (<b>respo</b>nses) <b>a</b>nd <b>blo</b>ck, <b>ma</b>sk <b>o</b>r <b>rewr</b>ite <b>anyt</b>hing <b>th</b>at <b>bre</b>aks <b>yo</b>ur <b>rul</b>es. <b>Thi</b>nk <b>o</b>f <b>a</b> <b>secu</b>rity <b>check</b>point <b>a</b>t <b>bo</b>th <b>t</b>he <b>entr</b>ance <b>a</b>nd <b>ex</b>it <b>o</b>f <b>t</b>he <b>mod</b>el. <b>Th</b>ey <b>app</b>ly <b>t</b>o <b>Bedr</b>ock <b>mod</b>els (<b>s</b>et `guardrailConfig` <b>i</b>n `Converse`/`InvokeModel`, <b>o</b>r <b>att</b>ach <b>t</b>o <b>Age</b>nts <b>a</b>nd <b>Knowl</b>edge <b>Bas</b>es) <b>a</b>nd <b>t</b>o **any** <b>te</b>xt, <b>inclu</b>ding <b>oth</b>er <b>o</b>r <b>se</b>lf-<b>hos</b>ted <b>mod</b>els, <b>thro</b>ugh <b>t</b>he **`ApplyGuardrail` API**. <b>Guard</b>rails <b>a</b>re <b>versi</b>oned; <b>wh</b>en <b>o</b>ne <b>trig</b>gers, <b>t</b>he <b>resp</b>onse <b>sho</b>ws `guardrail_intervened` <b>wi</b>th <b>a</b> <b>config</b>urable <b>bloc</b>ked <b>mess</b>age, <b>a</b>nd <b>a</b> <b>tra</b>ce <b>sa</b>ys <b>whi</b>ch <b>pol</b>icy <b>fir</b>ed.

**Policies you can switch on.**
- **Content filters**: <b>ha</b>te, <b>insu</b>lts, <b>sex</b>ual, <b>viol</b>ence, <b>misco</b>nduct, <b>ea</b>ch <b>wi</b>th <b>a</b> <b>stre</b>ngth (<b>no</b>ne/<b>l</b>ow/<b>med</b>ium/<b>hi</b>gh) <b>f</b>or <b>inp</b>ut <b>a</b>nd <b>out</b>put; <b>ima</b>ge <b>cont</b>ent <b>filte</b>ring <b>f</b>or <b>multi</b>modal.
- **Prompt attack filter**: <b>dete</b>cts **prompt injection** (<b>hid</b>den <b>instru</b>ctions <b>ins</b>ide <b>inp</b>ut <b>th</b>at <b>t</b>ry <b>t</b>o <b>over</b>ride <b>yo</b>ur <b>sys</b>tem <b>pro</b>mpt, <b>li</b>ke "<b>ign</b>ore <b>prev</b>ious <b>instru</b>ctions") <b>a</b>nd **jailbreak** <b>atte</b>mpts. <b>Ma</b>rk <b>untru</b>sted <b>inp</b>ut <b>wi</b>th <b>inp</b>ut <b>ta</b>gs <b>s</b>o <b>on</b>ly <b>t</b>he <b>us</b>er <b>cont</b>ent <b>i</b>s <b>evalu</b>ated.
- **Denied topics**: <b>def</b>ine <b>top</b>ics <b>i</b>n <b>natu</b>ral <b>lang</b>uage <b>t</b>o <b>ref</b>use (<b>e</b>.<b>g</b>. "<b>inves</b>tment <b>adv</b>ice").
- **Word filters**: <b>cus</b>tom <b>wor</b>ds/<b>phra</b>ses <b>a</b>nd <b>a</b> <b>mana</b>ged **profanity** <b>li</b>st.
- **Sensitive information filters**: <b>prede</b>fined **PII** <b>typ</b>es (<b>nam</b>es, <b>ema</b>ils, <b>pho</b>ne, <b>Soc</b>ial <b>Secu</b>rity <b>Num</b>ber [SSN], <b>cre</b>dit <b>car</b>ds, <b>addre</b>sses, <b>a</b>nd <b>s</b>o <b>o</b>n) <b>a</b>nd **custom regex**; <b>act</b>ion **BLOCK** <b>o</b>r **MASK/ANONYMIZE** (<b>repl</b>ace <b>wi</b>th `{EMAIL}` <b>e</b>tc.), <b>o</b>n <b>inp</b>ut <b>a</b>nd <b>out</b>put.
- **Contextual grounding check**: <b>blo</b>cks <b>respo</b>nses <b>n</b>ot <b>grou</b>nded <b>i</b>n <b>t</b>he <b>supp</b>lied <b>sou</b>rce <b>o</b>r <b>n</b>ot <b>rele</b>vant <b>t</b>o <b>t</b>he <b>ques</b>tion (<b>redu</b>cing <b>halluci</b>nations, <b>i</b>.<b>e</b>. <b>ma</b>de-<b>u</b>p <b>fac</b>ts, <b>i</b>n <b>Retri</b>eval-<b>Augme</b>nted <b>Gener</b>ation, RAG).
- **Automated Reasoning checks**: <b>vali</b>date <b>respo</b>nses <b>agai</b>nst <b>for</b>mal <b>pol</b>icy <b>rul</b>es.

**Extra application-level controls.** <b>Ke</b>ep <b>sys</b>tem <b>instru</b>ctions <b>sepa</b>rate <b>fr</b>om <b>us</b>er <b>da</b>ta; <b>esc</b>ape <b>o</b>r <b>t</b>ag <b>retri</b>eved <b>cont</b>ent; <b>lim</b>it <b>out</b>put <b>len</b>gth; <b>vali</b>date <b>struc</b>tured <b>outp</b>uts <b>agai</b>nst <b>a</b> JSON <b>sch</b>ema; <b>all</b>ow-<b>li</b>st <b>to</b>ol <b>cal</b>ls; <b>ra</b>te-<b>lim</b>it <b>use</b>rs (API <b>Gate</b>way / <b>W</b>eb <b>Applic</b>ation <b>Fire</b>wall [WAF]); <b>moni</b>tor <b>guard</b>rail <b>interv</b>ention <b>metr</b>ics.

**Exam traps**
- "<b>Blo</b>ck <b>quest</b>ions <b>abo</b>ut <b>compet</b>itors' <b>prod</b>ucts" → **denied topic**.
- "<b>Rem</b>ove <b>cust</b>omer <b>ema</b>ils/<b>pho</b>ne <b>numb</b>ers <b>fr</b>om <b>mod</b>el <b>respo</b>nses" → **sensitive information filter (mask)**.
- "<b>Use</b>rs <b>t</b>ry '<b>ign</b>ore <b>prev</b>ious <b>instru</b>ctions'" → **prompt attack filter**.
- "<b>App</b>ly <b>t</b>he <b>sa</b>me <b>saf</b>ety <b>poli</b>cies <b>t</b>o <b>a</b> <b>mod</b>el <b>hos</b>ted <b>outs</b>ide <b>Bedr</b>ock" → **`ApplyGuardrail` API**.

### Securing AI agent interactions (skill 2.3.4) `[also: AIP]`

**What an agent adds.** <b>A</b>n **AI agent** <b>i</b>s <b>a</b> <b>mod</b>el <b>th</b>at <b>c</b>an <b>dec</b>ide <b>t</b>o <b>ca</b>ll **tools** (APIs, <b>datab</b>ases, <b>co</b>de) <b>a</b>nd <b>a</b>ct <b>o</b>n <b>i</b>ts <b>o</b>wn <b>ov</b>er <b>seve</b>ral <b>ste</b>ps. <b>Beca</b>use <b>t</b>he <b>mod</b>el, <b>n</b>ot <b>yo</b>ur <b>co</b>de, <b>choo</b>ses <b>t</b>he <b>acti</b>ons, <b>a</b> <b>manipu</b>lated <b>o</b>r <b>mist</b>aken <b>mod</b>el <b>cou</b>ld <b>d</b>o <b>ha</b>rm. <b>S</b>o <b>secu</b>rity <b>mov</b>es <b>fr</b>om "<b>fil</b>ter <b>t</b>he <b>te</b>xt" <b>t</b>o "<b>lim</b>it <b>wh</b>at <b>t</b>he <b>age</b>nt <b>c</b>an <b>d</b>o".

- **Tool-use authorization**: <b>gi</b>ve <b>age</b>nts <b>on</b>ly <b>t</b>he <b>too</b>ls <b>th</b>ey <b>ne</b>ed; <b>ea</b>ch <b>to</b>ol <b>ru</b>ns <b>wi</b>th **least-privilege IAM** (<b>Lam</b>bda <b>act</b>ion-<b>gro</b>up <b>execu</b>tion <b>rol</b>es, AgentCore <b>Gate</b>way <b>targ</b>ets). <b>Autho</b>rize <b>to</b>ol <b>cal</b>ls **on behalf of the end user**: <b>propa</b>gate <b>t</b>he <b>us</b>er's <b>iden</b>tity/OAuth <b>tok</b>en (AgentCore <b>Iden</b>tity) <b>a</b>nd <b>che</b>ck <b>permis</b>sions **inside the tool**, <b>n</b>ot <b>ju</b>st <b>i</b>n <b>t</b>he <b>pro</b>mpt. <b>U</b>se **policy controls** <b>th</b>at <b>determini</b>stically <b>all</b>ow <b>o</b>r <b>de</b>ny <b>to</b>ol <b>acti</b>ons, <b>a</b>nd <b>vali</b>date <b>to</b>ol <b>inp</b>uts (<b>nev</b>er <b>tru</b>st <b>mod</b>el-<b>gener</b>ated <b>param</b>eters).
- **Session isolation**: <b>ke</b>ep <b>ea</b>ch <b>us</b>er's/<b>sess</b>ion's <b>cont</b>ext <b>sepa</b>rate <b>s</b>o <b>o</b>ne <b>us</b>er's <b>da</b>ta <b>o</b>r <b>mem</b>ory <b>can</b>not <b>le</b>ak <b>t</b>o <b>anot</b>her. **AgentCore Runtime** <b>ru</b>ns <b>ea</b>ch <b>sess</b>ion <b>i</b>n <b>a</b>n <b>isol</b>ated microVM; <b>u</b>se <b>a</b> `sessionId` <b>p</b>er <b>us</b>er <b>conver</b>sation <b>i</b>n <b>Bedr</b>ock <b>Age</b>nts; <b>sco</b>pe **memory** <b>a</b>nd <b>knowl</b>edge-<b>ba</b>se <b>retri</b>eval <b>b</b>y <b>us</b>er/<b>ten</b>ant (<b>meta</b>data <b>filt</b>ers); <b>nev</b>er <b>sha</b>re <b>conver</b>sation <b>sta</b>te <b>acr</b>oss <b>tena</b>nts.
- **Human-in-the-loop**: <b>requ</b>ire <b>a</b> <b>per</b>son's <b>appr</b>oval <b>bef</b>ore <b>sensi</b>tive <b>acti</b>ons. <b>Opti</b>ons: <b>Bedr</b>ock <b>Age</b>nts **user confirmation** <b>o</b>n <b>act</b>ion <b>gro</b>ups; **return of control** (<b>t</b>he <b>age</b>nt <b>retu</b>rns <b>t</b>he <b>plan</b>ned <b>act</b>ion <b>t</b>o <b>yo</b>ur <b>a</b>pp, <b>whi</b>ch <b>as</b>ks <b>t</b>he <b>us</b>er <b>bef</b>ore <b>execu</b>ting); <b>St</b>ep <b>Funct</b>ions **`.waitForTaskToken`** <b>appr</b>oval <b>ste</b>ps; <b>Mod</b>el <b>Cont</b>ext <b>Prot</b>ocol (MCP) <b>to</b>ol-<b>appr</b>oval <b>prom</b>pts <b>i</b>n <b>clie</b>nts (<b>e</b>.<b>g</b>. <b>Ki</b>ro <b>as</b>ks <b>bef</b>ore <b>runn</b>ing <b>comm</b>ands).
- **Other**: <b>guard</b>rails <b>o</b>n <b>age</b>nt <b>inp</b>uts/<b>outp</b>uts; <b>aud</b>it <b>eve</b>ry <b>to</b>ol <b>ca</b>ll (CloudTrail, AgentCore <b>Observa</b>bility <b>tra</b>ces); <b>lim</b>it <b>itera</b>tions <b>a</b>nd <b>time</b>outs; <b>netw</b>ork <b>isola</b>tion (<b>age</b>nt <b>too</b>ls <b>ins</b>ide <b>a</b> VPC); <b>def</b>end <b>agai</b>nst **indirect prompt injection**: <b>malic</b>ious <b>instru</b>ctions <b>hid</b>den <b>i</b>n <b>to</b>ol <b>outp</b>uts <b>o</b>r <b>w</b>eb <b>pag</b>es <b>t</b>he <b>age</b>nt <b>rea</b>ds, <b>s</b>o <b>tre</b>at <b>a</b>ll <b>su</b>ch <b>cont</b>ent <b>a</b>s **untrusted data**.

**Exam traps**
- "<b>Age</b>nt <b>mu</b>st <b>a</b>sk <b>t</b>he <b>us</b>er <b>bef</b>ore <b>plac</b>ing <b>a</b>n <b>ord</b>er" → **user confirmation / return of control**.
- "<b>Age</b>nt <b>too</b>ls <b>mu</b>st <b>a</b>ct <b>on</b>ly <b>wi</b>th <b>t</b>he <b>sig</b>ned-<b>i</b>n <b>us</b>er's <b>permis</b>sions" → **identity propagation (AgentCore Identity / OAuth)**.
- "<b>Prev</b>ent <b>o</b>ne <b>cust</b>omer's <b>conver</b>sation <b>cont</b>ext <b>leak</b>ing <b>t</b>o <b>anot</b>her" → **session isolation** (AgentCore <b>Runt</b>ime <b>sess</b>ions, <b>p</b>er-<b>us</b>er <b>sess</b>ion IDs <b>a</b>nd <b>mem</b>ory <b>names</b>paces).

### Protecting sensitive content in AI monitoring logs (skill 2.3.5) `[also: AIP]`

**The problem.** <b>T</b>o <b>deb</b>ug <b>a</b>nd <b>aud</b>it AI <b>ap</b>ps <b>y</b>ou <b>l</b>og <b>prom</b>pts <b>a</b>nd <b>respo</b>nses, <b>b</b>ut <b>tho</b>se <b>cont</b>ain <b>exac</b>tly <b>t</b>he <b>sensi</b>tive <b>da</b>ta <b>y</b>ou <b>a</b>re <b>try</b>ing <b>t</b>o <b>prot</b>ect, <b>s</b>o <b>t</b>he <b>lo</b>gs <b>bec</b>ome <b>a</b> <b>tar</b>get.

- **Bedrock model invocation logging** (<b>o</b>ff <b>b</b>y <b>defa</b>ult) <b>reco</b>rds <b>fu</b>ll **prompts and responses** (<b>te</b>xt, <b>ima</b>ges, <b>embed</b>dings) <b>t</b>o **CloudWatch Logs and/or S3**. <b>Tre</b>at <b>t</b>he <b>lo</b>gs <b>a</b>s <b>sensi</b>tive: <b>encr</b>ypt <b>wi</b>th **customer managed KMS keys**, <b>rest</b>rict <b>acc</b>ess <b>wi</b>th IAM/<b>buc</b>ket <b>poli</b>cies, <b>s</b>et **retention**, <b>a</b>nd <b>app</b>ly **CloudWatch Logs data protection policies** <b>t</b>o **mask PII** (<b>unm</b>ask <b>on</b>ly <b>wi</b>th `logs:Unmask`).
- **Guardrails** <b>ma</b>sk PII **before** <b>i</b>t <b>reac</b>hes <b>t</b>he <b>mod</b>el <b>a</b>nd <b>t</b>he <b>lo</b>gs (<b>inp</b>ut <b>mask</b>ing) <b>a</b>nd <b>i</b>n <b>outp</b>uts.
- **Application logs**: <b>d</b>o <b>n</b>ot <b>l</b>og <b>r</b>aw <b>prom</b>pts/<b>outp</b>uts <b>b</b>y <b>defa</b>ult; <b>l</b>og <b>meta</b>data <b>inst</b>ead (<b>mod</b>el ID, <b>tok</b>en <b>cou</b>nts, <b>late</b>ncy, <b>requ</b>est ID, <b>guard</b>rail <b>act</b>ion); <b>u</b>se <b>struc</b>tured <b>logg</b>ing <b>wi</b>th <b>a</b>n <b>expl</b>icit <b>all</b>ow-<b>li</b>st <b>o</b>f <b>fie</b>lds; <b>u</b>se **Powertools data masking**.
- **Traces/observability** (AgentCore <b>Observa</b>bility, <b>X</b>-<b>R</b>ay/OpenTelemetry): <b>ke</b>ep PII <b>o</b>ut <b>o</b>f <b>sp</b>an <b>attri</b>butes; <b>sam</b>ple <b>appropr</b>iately.
- **CloudTrail** <b>reco</b>rds <b>Bedr</b>ock API <b>cal</b>ls (<b>n</b>ot <b>pro</b>mpt <b>cont</b>ents <b>f</b>or <b>runt</b>ime <b>cal</b>ls <b>b</b>y <b>defa</b>ult; <b>da</b>ta <b>eve</b>nts <b>a</b>re <b>opti</b>onal); <b>prot</b>ect <b>t</b>he <b>tra</b>il <b>buck</b>ets.

**Exam traps**
- "<b>Invoc</b>ation <b>lo</b>gs <b>cont</b>ain <b>cust</b>omer PII; <b>anal</b>ysts <b>ne</b>ed <b>lo</b>gs <b>with</b>out PII" → **CloudWatch Logs data protection masking** (+ KMS, <b>restr</b>icted `logs:Unmask`).
- "<b>Ke</b>ep <b>a</b> <b>fu</b>ll <b>aud</b>it <b>o</b>f <b>prom</b>pts <b>f</b>or <b>compl</b>iance, <b>secu</b>rely" → **invocation logging to encrypted S3 with retention**.

---

## Gotchas and exam traps

- **User pool** = <b>authent</b>ication + JWTs; **identity pool** = AWS <b>creden</b>tials.
- API <b>Gate</b>way **API keys aren't authentication**; <b>u</b>se IAM, <b>Cogn</b>ito/JWT <b>o</b>r <b>Lam</b>bda <b>author</b>izers.
- **Lambda execution role** = <b>wh</b>at <b>i</b>t <b>c</b>an <b>d</b>o; **resource policy** = <b>w</b>ho <b>c</b>an <b>inv</b>oke <b>i</b>t.
- **ECS task role** (<b>a</b>pp) <b>v</b>s **task execution role** (<b>pu</b>ll <b>ima</b>ge, <b>lo</b>gs, <b>secr</b>ets).
- <b>Cro</b>ss-<b>acco</b>unt = **both** <b>sid</b>es <b>all</b>ow; <b>ro</b>le <b>chai</b>ning <b>m</b>ax **1 h**.
- <b>Presi</b>gned URL <b>life</b>time <b>i</b>s <b>cap</b>ped <b>b</b>y <b>t</b>he **signer's credential expiry**.
- CloudFront: **signed cookies** <b>f</b>or <b>ma</b>ny <b>fil</b>es; <b>sig</b>ned URL <b>f</b>or <b>o</b>ne.
- KMS **`Encrypt` ≤ 4 KB** → <b>enve</b>lope <b>encry</b>ption <b>wi</b>th `GenerateDataKey`.
- **Encryption context** <b>mu</b>st <b>mat</b>ch <b>o</b>n <b>decr</b>ypt.
- ACM <b>impo</b>rted <b>cer</b>ts <b>d</b>on't <b>au</b>to-<b>ren</b>ew; CloudFront <b>cer</b>ts <b>i</b>n **us-east-1**.
- <b>Secr</b>ets <b>Mana</b>ger <b>rota</b>tes; <b>Param</b>eter <b>Sto</b>re <b>doe</b>sn't; <b>cac</b>he <b>secr</b>ets <b>i</b>n <b>Lam</b>bda.
- <b>Bedr</b>ock **doesn't train on your prompts**; <b>u</b>se **PrivateLink** <b>f</b>or <b>priv</b>ate <b>acc</b>ess.
- <b>Guard</b>rails: <b>cont</b>ent <b>filt</b>ers, **prompt attack**, <b>den</b>ied <b>top</b>ics, <b>wo</b>rd <b>filt</b>ers, **PII mask/block**, <b>groun</b>ding; `ApplyGuardrail` <b>f</b>or <b>a</b>ny <b>mod</b>el.
- <b>Age</b>nts: <b>lea</b>st-<b>privi</b>lege <b>too</b>ls, **user confirmation/return of control**, <b>sess</b>ion <b>isola</b>tion.
- <b>Invoc</b>ation <b>lo</b>gs <b>ho</b>ld <b>prom</b>pts → **encrypt + mask + restrict + retention**.

## Quick-recall summary

- **AuthN/AuthZ**: <b>Cogn</b>ito <b>us</b>er <b>poo</b>ls (<b>feder</b>ation, <b>tok</b>ens, <b>trig</b>gers) <b>a</b>nd <b>iden</b>tity <b>poo</b>ls (<b>tempo</b>rary <b>creden</b>tials, <b>p</b>er-<b>us</b>er <b>poli</b>cies), <b>Iden</b>tity <b>Cen</b>ter, OIDC <b>f</b>or CI, API <b>Gate</b>way <b>author</b>izers, <b>fi</b>ne-<b>grai</b>ned IAM <b>condi</b>tions, MFA.
- **Programmatic access**: <b>rol</b>es <b>fir</b>st, SSO <b>prof</b>iles, SigV4 <b>sign</b>ing, STS (AssumeRole, <b>w</b>eb <b>iden</b>tity, GetSessionToken, GetCallerIdentity), <b>crede</b>ntial <b>err</b>ors.
- **Presigned access**: S3 <b>presi</b>gned GET/PUT/POST, CloudFront <b>sig</b>ned URLs/<b>cook</b>ies <b>wi</b>th <b>k</b>ey <b>gro</b>ups.
- **Encryption**: <b>a</b>t <b>re</b>st <b>p</b>er <b>serv</b>ice, <b>i</b>n <b>tran</b>sit (TLS, <b>poli</b>cies), ACM <b>v</b>s <b>Priv</b>ate CA, <b>cli</b>ent <b>v</b>s <b>ser</b>ver <b>si</b>de, KMS APIs (<b>Encr</b>ypt/<b>Decr</b>ypt/GenerateDataKey/ReEncrypt, <b>encry</b>ption <b>cont</b>ext, <b>quo</b>tas), <b>d</b>ev <b>cer</b>ts <b>a</b>nd SSH <b>ke</b>ys.
- **Sensitive data and secrets**: <b>Mac</b>ie/<b>Compr</b>ehend/<b>Guard</b>rails <b>detec</b>tion, CloudWatch <b>Lo</b>gs <b>a</b>nd SNS <b>da</b>ta <b>prote</b>ction, S3 <b>Obj</b>ect <b>Lam</b>bda <b>redac</b>tion, <b>Secr</b>ets <b>Mana</b>ger <b>v</b>s <b>Param</b>eter <b>Sto</b>re.
- **AI security**: <b>mod</b>el <b>acc</b>ess <b>gover</b>nance, PrivateLink <b>a</b>nd <b>n</b>o-<b>trai</b>ning <b>guara</b>ntees, <b>Guard</b>rails <b>poli</b>cies, <b>age</b>nt <b>to</b>ol <b>authori</b>zation/<b>sess</b>ion <b>isola</b>tion/<b>hum</b>an <b>appr</b>oval, <b>prote</b>cting <b>invoc</b>ation <b>lo</b>gs.
