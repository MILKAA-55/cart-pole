# Cart-Pole | Documentation (to build it)

Welcome to this documentation to build a Cart-Pole Swing-Up, based on an Inverted pendululum with Reinforcement Learning! 

> [!Note]
> ⚠️ This project is in development.

# Useful links (acknowlegments necessary):

- [Inverted pendulum](https://en.wikipedia.org/wiki/Inverted_pendulum)

- [Reinforcement Learning](https://en.wikipedia.org/wiki/Reinforcement_learning)

- [Cool mini-game "Can you balance this cartpole?" ](https://jeffjar.me/cartpole.html)

- [Optional: playlist Youtube demo](https://youtube.com/playlist?list=PLXDPiFx3gLow&si=QsMpz0Lwcd2JL_Nh)

# Start

It consists of holding an articulated pole vertically on a mobile cart by applying only horizontal forces (left or right) to the cart. And, possible to do a swing-up, that means, when the pole is down, possible to automatically swing up.

<div align="center">
  <img src="/img/cart_pole2.gif" alt="Cart-Pole" />
  <br />
  <sub>GIF from <a href="https://aidenswann.com/projects/cartpole">aidenswann.com</a></sub>
</div>

We want to swing-up and stabilize the pendulum by applying only horizontal forces and driven by AI, using Reinforcement Learning. 

# Hardware: 

- Esp32 CH340C TYPE-C USB 
- Motor: NEMA 17 (17HS8401S)
- Driver: TMC2209
- AS5600 "XU- 101020692 Grove - 12-bit": Magnetic angle sensor, it continuously measures the exact 0 angle of the rod (of the pendulum) with respect to the vertical.


> [!NOTE]
> The shopping cart (bought at Aliexpress) is completly available and free! 
[Here](https://www.aliexpress.com/p/wish-manage/share.html?spm=a2g0o.best.headerAcount.6.375e2c25dEDfL3&_gl=1*su7fk2*_gcl_au*MTY5NzI5MDYxNi4xNzkxOTA5MjA1*_ga*MjEwMDM3NDc0MS4xNzgzMDI1MjU3*_ga_VED1YSGNC7*czE3OTYwNjEyODEkbzIxNCRnMSR0MTc5NjA2MjIyNyRqNjAkbDAkaDA.&smbPageCode=wishlist-amp&spreadId=9D17F73AD6E3321969CEB72831C0C71B972EDA7A956C00697D63E0DAFCB666C2)

> [!Warning]
> If the link is broken (inaccessible), see at Docs/bom.md, for more details/information.