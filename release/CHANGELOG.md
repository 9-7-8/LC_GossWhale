# Changelog

## 0.1.3
- As long as the ship (about 24 m) by default: new setting Size / ShipLengths = 1 (the old LengthVsShip = 0.5 line in
  settings files is no longer read).
- It only comes down to rest where its body has room (not into the ship, buildings, rocks or a hillside); otherwise it
  swims on and tries again a few seconds later.

## 0.1.2
- Its slow up-and-down drift follows the network's shared clock, so every player sees it at the same height (a joiner
  saw it 2.8 m lower than the host).
- Tested with two players over LAN (two copies on one PC): same size, height and glow colour on both; a joiner's hit
  makes it go after the joiner only.

## 0.1.1
- Sounds: two whale songs it sings now and then while calm, and a call when it turns on someone (from Pixabay).

## 0.1.0
- First pre-release: the Goss Whale floats over the moons, rests now and then, and fights back only against whoever hurt
  it (players, Old Birds whose missiles hit it, other monsters). Sized to half the ship (11.9 m). Markings and glow organ
  cycle through the colours. No sounds yet.
- Needs Monster Framework 0.1.14 (Neutral hunt style, OnExplosion hook, Provoke).
