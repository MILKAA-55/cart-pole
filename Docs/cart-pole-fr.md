# Cart-Pole | Documentation (Pour le construire)

Bienvenue sur cette documentation pour construire un Cart-Pole Swing-Up, basé sur une pendule inversé avec de l'Apprentissage par Renforcement (RL / Reinforcement Learning) ! 

La pendule inversé (sur chariot ou non) est un problème classique dans les mathématiques appliquées et la physique non-linéaire.    


> [!Note]
> ⚠️ Ce projet est en cours de développement

# Liens utile (connaissances nécessaires) :

- [Pendule inversé / Inverted pendulum](https://en.wikipedia.org/wiki/Pendule_invers%C3%A9)

- [Apprentissage par Renforcment / Reinforcement Learning](https://en.wikipedia.org/wiki/Reinforcement_learning)

- [Cool mini-jeu "Can you balance this cartpole?" ](https://jeffjar.me/cartpole.html)

- [Optionnel : playlist Youtube démonstration](https://youtube.com/playlist?list=PLXDPiFx3gLow&si=QsMpz0Lwcd2JL_Nh)


# Commencez

Il consiste à maintenir une pendule à la verticale sur un chariot mobile en appliquant uniquement des forces horizontales (gauche ou droite) au chariot.

<div align="center">
  <img src="/img/cart_pole2.gif" alt="Cart-Pole" />
  <br />
  <sub>GIF provennant de <a href="https://aidenswann.com/projects/cartpole">aidenswann.com</a></sub>
</div>

Nous souhaitons swing-up (balancer du bas vers le haut) et stabiliser la pendule, en appliquant uniquement des forces horizontales, piloté via une IA, en utilisant du Reinforcement Learning. 

L'idée est de pouvoir balancer naturellement et ainsi qu'une correction stabilisante s'applique, plusieurs itérations (de la part de l'ia) devront être prise en compte! Ainsi, l'ia sera récompensé si elle a fait une bonne action (bien stabilisé) et sera pénaliser si erreur, automatiquement, l'ia estime quelle action a la plus forte probabilité / espérance de mener à de bonnes récompenses au fil des essais.

C'est le principe même fondamental de la Apprentisage par Renforcement, souvent écrit en anglais "Reinforcement Learning". 

Je documenterai tout, n'ayez crainte ! Cette documentation exige une bonne connaisance en électronique et programmation. 

# Hardware: 

## Bom: 

- Esp32 CH340C TYPE-C USB 
- Motor: NEMA 17 (17HS8401S)
- Driver: TMC2209
- AS5600 "XU- 101020692 Grove - 12-bit": Magnetic angle sensor, it continuously measures the exact 0 angle of the rod (of the pendulum) with respect to the vertical.


> [!NOTE]
> Le panier d'achat (acheté sur Aliexpress) est complètement accesible gratuitement! 
[Ici](https://www.aliexpress.com/p/wish-manage/share.html?spm=a2g0o.best.headerAcount.6.375e2c25dEDfL3&_gl=1*su7fk2*_gcl_au*MTY5NzI5MDYxNi4xNzkxOTA5MjA1*_ga*MjEwMDM3NDc0MS4xNzgzMDI1MjU3*_ga_VED1YSGNC7*czE3OTYwNjEyODEkbzIxNCRnMSR0MTc5NjA2MjIyNyRqNjAkbDAkaDA.&smbPageCode=wishlist-amp&spreadId=9D17F73AD6E3321969CEB72831C0C71B972EDA7A956C00697D63E0DAFCB666C2)

> [!Warning]
> Si les liens sont inaccessible, référez-vous à Docs/bom-fr.md, pour plus d'informations à propos des composants.

# Contexte : 

Ce projet est très satisfaisant et agréable à regarder, et c'est cela qui m'a poussé à construire ce projet. J'ai bien galérer pour les équations et math appliqué (c'est pas de mon niveau d'étude)... Mais, on peux facilement résoudre ces problèmes avec nos outils d'aujourd'hui (Wikipédia, llm, reddit, youtube et site web...). 


# Remerciements/Aides : 

Merci Beaucoup à [KousheekC](https://www.instructables.com/member/KousheekC) pour son travail publié sur [instructables (lien vers le tuto)](https://www.instructables.com/Inverted-Pendulum-Control-Theory-and-Dynamics/).

Merci à [Aidenswann](https://aidenswann.com/projects/cartpole).

Merci à Benwiener de son blog : https://blog.benwiener.com/programming/2018/05/10/cart-pole.html.

Merci à Wikipédia et à tous les créateurs des vidéos de ma playlist ["Cart-Pole"](https://youtube.com/playlist?list=PLXDPiFx3gLow&si=QsMpz0Lwcd2JL_Nh).