# Changelog

## [0.5.9](https://github.com/sean-reid/jamstream/compare/v0.5.8...v0.5.9) (2026-12-15)


### Bug Fixes

* **protocol:** give a frame 48 attempts before abandoning it ([#663](https://github.com/sean-reid/jamstream/issues/663)) ([e2086ed](https://github.com/sean-reid/jamstream/commit/e2086eddd5273dba8d229959490e27d9fde010ce))

## [0.5.8](https://github.com/sean-reid/jamstream/compare/v0.5.7...v0.5.8) (2026-12-14)


### Bug Fixes

* **deps:** clear the cargo-audit failures on main ([b26e7ec](https://github.com/sean-reid/jamstream/commit/b26e7ecdd7fb71a5ae78b45cf4192d895373089f))

## [0.5.7](https://github.com/sean-reid/jamstream/compare/v0.5.6...v0.5.7) (2026-11-26)


### Features

* pick which input pair a wider interface sends ([#651](https://github.com/sean-reid/jamstream/issues/651)) ([1933bed](https://github.com/sean-reid/jamstream/commit/1933bed8db4724991325e0b64e3d8f65ede65169))


### Bug Fixes

* point the site, installers and package metadata at jamstream.seanre.id ([#656](https://github.com/sean-reid/jamstream/issues/656)) ([f2f06e4](https://github.com/sean-reid/jamstream/commit/f2f06e453b07db45610043382cbb391fc0cf1070))
* update url for RUSTSEC-2026-0592 and build cleanly on Rust 1.100 ([#657](https://github.com/sean-reid/jamstream/issues/657)) ([30f37e7](https://github.com/sean-reid/jamstream/commit/30f37e7374317fb83c40c98dea7566367541f9e7))

## [0.5.6](https://github.com/sean-reid/jamstream/compare/v0.5.5...v0.5.6) (2026-10-30)


### Features

* **client:** pick which input the uplink carries ([#646](https://github.com/sean-reid/jamstream/issues/646)) ([5c7a520](https://github.com/sean-reid/jamstream/commit/5c7a5208b88cd24535941e3b08f111d495896a7d))
* stereo uplink as a per-musician opt-in ([#649](https://github.com/sean-reid/jamstream/issues/649)) ([f24cb45](https://github.com/sean-reid/jamstream/commit/f24cb45b9a916a1fb95e979ccc27d08c411cbf76))

## [0.5.5](https://github.com/sean-reid/jamstream/compare/v0.5.4...v0.5.5) (2026-10-25)


### Security

* **deps:** move past the October advisories ([#637](https://github.com/sean-reid/jamstream/issues/637)) ([7023127](https://github.com/sean-reid/jamstream/commit/702312718c90570fbb5fa72de06ddab8597f87a7))


### Features

* **client:** say that recording is armed until the first take ([#638](https://github.com/sean-reid/jamstream/issues/638)) ([f3f618f](https://github.com/sean-reid/jamstream/commit/f3f618f5ee884c4bc813f0e8904e2676913e1333))


### Bug Fixes

* **client:** say in the wizard that arming is not recording ([#636](https://github.com/sean-reid/jamstream/issues/636)) ([d024010](https://github.com/sean-reid/jamstream/commit/d024010da98d634fb4ac0ce9cbcb9dd25a3becfe))
* end a session only after a take in flight is safe ([#635](https://github.com/sean-reid/jamstream/issues/635)) ([9274343](https://github.com/sean-reid/jamstream/commit/9274343bc9ce0f02a710d2c5267f936a1b500b33))

## [0.5.4](https://github.com/sean-reid/jamstream/compare/v0.5.3...v0.5.4) (2026-09-25)


### Security

* **deps:** move h2, rustls, rtrb and chacha20 past open advisories ([#627](https://github.com/sean-reid/jamstream/issues/627)) ([a1f998b](https://github.com/sean-reid/jamstream/commit/a1f998b6cb0a251b5b46a414401b53c6999fee5a))

## [0.5.3](https://github.com/sean-reid/jamstream/compare/v0.5.2...v0.5.3) (2026-08-14)


### Bug Fixes

* **ci:** count the month's last day without cal ([#620](https://github.com/sean-reid/jamstream/issues/620)) ([684604c](https://github.com/sean-reid/jamstream/commit/684604cea947d38727bd479163147ecfe0487661))

## [0.5.2](https://github.com/sean-reid/jamstream/compare/v0.5.1...v0.5.2) (2026-08-11)


### Bug Fixes

* **client:** react to a shallow playout ring in ticks, not seconds ([#618](https://github.com/sean-reid/jamstream/issues/618)) ([c1d48fb](https://github.com/sean-reid/jamstream/commit/c1d48fb3b95f2f360b7ecef1429e119f8a41f6d1))

## [0.5.1](https://github.com/sean-reid/jamstream/compare/v0.5.0...v0.5.1) (2026-08-11)


### Features

* **client:** total the takes nothing is going to delete ([#614](https://github.com/sean-reid/jamstream/issues/614)) ([a8dfd00](https://github.com/sean-reid/jamstream/commit/a8dfd0065debb212a5328e8ef6b06768fa20659f))


### Bug Fixes

* **client:** read a take off the disk, not off the listing ([#612](https://github.com/sean-reid/jamstream/issues/612)) ([4eb1548](https://github.com/sean-reid/jamstream/commit/4eb1548f052ae4282931ce2104b9cc3bf581adea))
* **cli:** read a take off this disk before saying a session has none ([#616](https://github.com/sean-reid/jamstream/issues/616)) ([a596c1b](https://github.com/sean-reid/jamstream/commit/a596c1bf6b60a0054275d4dcf5801ee38163bf5c))

## [0.5.0](https://github.com/sean-reid/jamstream/compare/v0.4.2...v0.5.0) (2026-08-10)


### ⚠ BREAKING CHANGES

* **protocol:** let a musician ask to hear themselves in their mix ([#517](https://github.com/sean-reid/jamstream/issues/517))

### Features

* **client:** add a command and snapshot field to hear yourself ([#522](https://github.com/sean-reid/jamstream/issues/522)) ([b51d6bc](https://github.com/sean-reid/jamstream/commit/b51d6bc69ca83ca56921608d29a18d1caa88c1f3))
* **client:** hold the playout cushion through a take ([#593](https://github.com/sean-reid/jamstream/issues/593)) ([9e7c1be](https://github.com/sean-reid/jamstream/commit/9e7c1be66efd19f13a4f6ed8fa3077a3fc57e3bc))
* **client:** measure how close the playout ring came to empty ([#542](https://github.com/sean-reid/jamstream/issues/542)) ([73a1e1e](https://github.com/sean-reid/jamstream/commit/73a1e1e4c01a45b5f124b8403de01a8a69a7700f))
* **client:** move the playout cushion from the water mark ([#592](https://github.com/sean-reid/jamstream/issues/592)) ([0ef3700](https://github.com/sean-reid/jamstream/commit/0ef3700c6237a12bb8619c7e93bbb14b8769f443))
* **client:** offer hearing yourself through the server on the Audio tab ([#526](https://github.com/sean-reid/jamstream/issues/526)) ([dbe83ed](https://github.com/sean-reid/jamstream/commit/dbe83ed8f0fbad9fad1a5b2b672fa730f659ed0a))
* **client:** offer hearing yourself when the latency says it would help ([#555](https://github.com/sean-reid/jamstream/issues/555)) ([da6028a](https://github.com/sean-reid/jamstream/commit/da6028afcb87c1500b13384449ea070a348d8cab))
* **client:** pin the playout depth to the buffer size when asked ([#605](https://github.com/sean-reid/jamstream/issues/605)) ([6e066d0](https://github.com/sean-reid/jamstream/commit/6e066d0b2fb66f3cab0d5fea86cd0801f171dfbc))
* **client:** say what the buffer is holding and ask for a size at the ceiling ([#594](https://github.com/sean-reid/jamstream/issues/594)) ([fbe7a09](https://github.com/sean-reid/jamstream/commit/fbe7a09e33fc641005c94c341285a504e6b4ac48))
* **client:** say when a device keeps stopping and reopening ([#558](https://github.com/sean-reid/jamstream/issues/558)) ([0c7a66d](https://github.com/sean-reid/jamstream/commit/0c7a66d75840097fe65cd0512f165a7052c280d7))
* **client:** say when the audio is crackling, where somebody can act on it ([#527](https://github.com/sean-reid/jamstream/issues/527)) ([0b196f4](https://github.com/sean-reid/jamstream/commit/0b196f403f527083a82324c972473afeff3a9da7))
* **protocol:** let a musician ask to hear themselves in their mix ([#517](https://github.com/sean-reid/jamstream/issues/517)) ([5623992](https://github.com/sean-reid/jamstream/commit/5623992395c78eabdd3bf3d99ddb37c253801162))


### Bug Fixes

* **ci:** one release build per tag, and refuse a release that disagrees ([#519](https://github.com/sean-reid/jamstream/issues/519)) ([d1086a0](https://github.com/sean-reid/jamstream/commit/d1086a0c5d15b76d420926a9361e03f872c592d9))
* **client:** carry the playout cushion in mouth to ear ([#584](https://github.com/sean-reid/jamstream/issues/584)) ([3fcc947](https://github.com/sean-reid/jamstream/commit/3fcc947a29a9cf058b34c0b8a369c2a704f2e83f))
* **client:** charge both network legs in mouth to ear ([#588](https://github.com/sean-reid/jamstream/issues/588)) ([f5b1370](https://github.com/sean-reid/jamstream/commit/f5b137015ef5fce3e376cb19b98e307e25d00f25))
* **client:** charge the server's jitter buffer and sum the figure from its terms ([#595](https://github.com/sean-reid/jamstream/issues/595)) ([176d4ac](https://github.com/sean-reid/jamstream/commit/176d4aceff6943ee81cdaa3b85f8e941122398c0))
* **client:** hide the exclusive-access checkbox off Windows ([#538](https://github.com/sean-reid/jamstream/issues/538)) ([37c6093](https://github.com/sean-reid/jamstream/commit/37c6093997c068cbc777ad021f8314a04b6cb081))
* **client:** hold a cushion in the demo and measure the drawer's own body ([#600](https://github.com/sean-reid/jamstream/issues/600)) ([dd9b2ec](https://github.com/sean-reid/jamstream/commit/dd9b2ec1d5d87e944775ef686019a417ffe4e70f))
* **client:** one Back button when a launch fails ([#518](https://github.com/sean-reid/jamstream/issues/518)) ([f125b16](https://github.com/sean-reid/jamstream/commit/f125b16ce49e59b77b2e911061b3ae92a24c0532))
* **client:** read loss per direction, as a rate ([#554](https://github.com/sean-reid/jamstream/issues/554)) ([3ca2ec4](https://github.com/sean-reid/jamstream/commit/3ca2ec43626e90f0678fcd67e57d9c2001f197ee))
* **client:** stop the Audio tab cutting its own warning ([#608](https://github.com/sean-reid/jamstream/issues/608)) ([9b7674c](https://github.com/sean-reid/jamstream/commit/9b7674c0447f63b6159f9eb8061f3cc32e97bc86))
* **cloud:** launch a local session only once it can be stopped ([#587](https://github.com/sean-reid/jamstream/issues/587)) ([2af5524](https://github.com/sean-reid/jamstream/commit/2af5524976eca13bacb30c6d37a803be89aca8cf))
* **cloud:** spell the shutdown marker once, and assert the goodbye ([#573](https://github.com/sean-reid/jamstream/issues/573)) ([837b0c2](https://github.com/sean-reid/jamstream/commit/837b0c2b66ee675af107a602c6a4c503104bdaa3))
* **engine:** stop a buffer change from silencing somebody for good ([#525](https://github.com/sean-reid/jamstream/issues/525)) ([16790ab](https://github.com/sean-reid/jamstream/commit/16790ab8622bd62926d277f2e9a5fbfa44b96709))
* **protocol:** refuse a control datagram with bytes left over ([#582](https://github.com/sean-reid/jamstream/issues/582)) ([1602cea](https://github.com/sean-reid/jamstream/commit/1602cea168a9676997e9273f0ca5635ee85973a1))
* **protocol:** refuse a handshake payload with bytes left over ([#586](https://github.com/sean-reid/jamstream/issues/586)) ([787e3e4](https://github.com/sean-reid/jamstream/commit/787e3e41b0990ea06fbc2a437e8826f606921251))


### Performance Improvements

* **client:** schedule and time the thread that fills playout ([#547](https://github.com/sean-reid/jamstream/issues/547)) ([4ea1064](https://github.com/sean-reid/jamstream/commit/4ea10640eb8d61e0c73acb6b6cba61b96cbee281))

## [0.4.2](https://github.com/sean-reid/jamstream/compare/v0.4.1...v0.4.2) (2026-08-09)


### Bug Fixes

* **ci:** keep a release private until its assets are all there ([#505](https://github.com/sean-reid/jamstream/issues/505)) ([b4138f8](https://github.com/sean-reid/jamstream/commit/b4138f80213b68b8f82edf239d1331849c700f7a))
* **cloud:** pin an ffmpeg upstream keeps, and notice when one rots ([#507](https://github.com/sean-reid/jamstream/issues/507)) ([8729c29](https://github.com/sean-reid/jamstream/commit/8729c29338351ea57bc16046f53bd0e9b8d77f3a))
* **stream:** the session VM declares its layout instead of being sniffed ([#508](https://github.com/sean-reid/jamstream/issues/508)) ([82a71be](https://github.com/sean-reid/jamstream/commit/82a71bee7bcdcc2fda6ee5e4df76fe3c6f89e4af))

## [0.4.1](https://github.com/sean-reid/jamstream/compare/v0.4.0...v0.4.1) (2026-08-09)


### Features

* **client:** keep what costs money on screen and fill the rest ([#491](https://github.com/sean-reid/jamstream/issues/491)) ([2d4235c](https://github.com/sean-reid/jamstream/commit/2d4235cb072355fe4e751b081d950bae0add159e))
* **client:** warn on a dropout the listener actually heard ([#477](https://github.com/sean-reid/jamstream/issues/477)) ([a727053](https://github.com/sean-reid/jamstream/commit/a727053b514a266b4e4677459f717744b30daa9f))


### Bug Fixes

* **client:** let home scroll and put the sweep report where you pressed ([#490](https://github.com/sean-reid/jamstream/issues/490)) ([0768617](https://github.com/sean-reid/jamstream/commit/076861777c8cc9ac978345e8036388ff97313bc3))
* **cloud:** close the firewall the session opened, not the next sweep ([#492](https://github.com/sean-reid/jamstream/issues/492)) ([191881a](https://github.com/sean-reid/jamstream/commit/191881a4e22176d14a0877587e63ac71b7756cfd))

## [0.4.0](https://github.com/sean-reid/jamstream/compare/v0.3.0...v0.4.0) (2026-08-07)


### ⚠ BREAKING CHANGES

* **protocol:** bring a cloud session's server log home ([#470](https://github.com/sean-reid/jamstream/issues/470))

### Features

* **protocol:** bring a cloud session's server log home ([#470](https://github.com/sean-reid/jamstream/issues/470)) ([c5059bf](https://github.com/sean-reid/jamstream/commit/c5059bfbcc5507950df270e615b52dc39cd71c65))


### Bug Fixes

* **client:** keep pulling playout when the device stops taking audio ([#462](https://github.com/sean-reid/jamstream/issues/462)) ([ab4e2e2](https://github.com/sean-reid/jamstream/commit/ab4e2e2157419434e75710ffeb302048d082582e))
* **client:** two Windows defects from a joiner's log ([#466](https://github.com/sean-reid/jamstream/issues/466)) ([63831ec](https://github.com/sean-reid/jamstream/commit/63831ecaa491bf63492741bde8552fafe73ee4a6))
* **stream:** root a local session's broadcast layout somewhere writable ([#468](https://github.com/sean-reid/jamstream/issues/468)) ([4cf4f88](https://github.com/sean-reid/jamstream/commit/4cf4f88d270e442dc33340d663c1d53aeaa1e30e))

## [0.3.0](https://github.com/sean-reid/jamstream/compare/v0.2.1...v0.3.0) (2026-08-07)


### ⚠ BREAKING CHANGES

* **server:** check the relay is up and tell the host when it is not ([#455](https://github.com/sean-reid/jamstream/issues/455))

### Features

* **client:** warn when a connected session is handing out silence ([#454](https://github.com/sean-reid/jamstream/issues/454)) ([4d6241d](https://github.com/sean-reid/jamstream/commit/4d6241d8e02302854928a24dfe59b305d8180121))
* **server:** check the relay is up and tell the host when it is not ([#455](https://github.com/sean-reid/jamstream/issues/455)) ([90c298f](https://github.com/sean-reid/jamstream/commit/90c298f34b8160332f8be6483705e890b82afac6))


### Bug Fixes

* **client:** hold captured audio while the session comes up ([#458](https://github.com/sean-reid/jamstream/issues/458)) ([236a403](https://github.com/sean-reid/jamstream/commit/236a403b32662b46f766d50775b7890bf8401d31))
* **stream:** a destination is Live when its pusher reports a push ([#456](https://github.com/sean-reid/jamstream/issues/456)) ([3378f83](https://github.com/sean-reid/jamstream/commit/3378f83ba5c251d26eafa92e1edbe56beefc9fce))
* **stream:** report what a broadcast child printed, not its exit code ([#443](https://github.com/sean-reid/jamstream/issues/443)) ([f46bdad](https://github.com/sean-reid/jamstream/commit/f46bdad326b902dee058fee535fccb9efef5531d))

## [0.2.1](https://github.com/sean-reid/jamstream/compare/v0.2.0...v0.2.1) (2026-08-02)


### Features

* **site:** pin the POSIX installer to a release, and copy the theme fonts ([#429](https://github.com/sean-reid/jamstream/issues/429)) ([febc594](https://github.com/sean-reid/jamstream/commit/febc5948dcc06bfb9f6da55652e2febabe7a7c8f))


### Bug Fixes

* the secrets this keeps on disk ([#408](https://github.com/sean-reid/jamstream/issues/408)) ([2050997](https://github.com/sean-reid/jamstream/commit/2050997ca866481fbd42d91d7b6c2ced7a75ccca))


### Performance Improvements

* **broadcast:** cut the card's mono down to the digits it draws ([#432](https://github.com/sean-reid/jamstream/issues/432)) ([cfa8f41](https://github.com/sean-reid/jamstream/commit/cfa8f4165ccab7a430db9075295aca23f8ac5f5c))
* **client:** one snapshot per frame ([#409](https://github.com/sean-reid/jamstream/issues/409)) ([10702c2](https://github.com/sean-reid/jamstream/commit/10702c207125f7f7a3cf357295255a94c8076ed6))

## [0.2.0](https://github.com/sean-reid/jamstream/compare/v0.1.6...v0.2.0) (2026-08-02)


### ⚠ BREAKING CHANGES

* **protocol:** the cookie challenge wire format changed and PROTOCOL_VERSION is now 2. A 0.1.x peer draws the authenticated version reject instead of a session, which is deliberate pre-1.0.

### Features

* any device rate carries a 48 kHz session ([#367](https://github.com/sean-reid/jamstream/issues/367)) ([f299d4e](https://github.com/sean-reid/jamstream/commit/f299d4efed92612f773320a9997c29f6c6d2efbb))
* **audio-io:** a 48 kHz boundary for devices that cannot clock there ([#365](https://github.com/sean-reid/jamstream/issues/365)) ([2afe783](https://github.com/sean-reid/jamstream/commit/2afe7838b2128a63484b543f1d65e2332cf5a421))
* **client:** a host can say who they are ([#403](https://github.com/sean-reid/jamstream/issues/403)) ([6a652a0](https://github.com/sean-reid/jamstream/commit/6a652a0274ab3689e34e4dc18aaa972b801dd0b7))
* **client:** a session screen that tells the truth ([#366](https://github.com/sean-reid/jamstream/issues/366)) ([852c594](https://github.com/sean-reid/jamstream/commit/852c59407a1a50b679fedde95e54f889fd5dd749)), closes [#357](https://github.com/sean-reid/jamstream/issues/357)
* **client:** a Windows exe that says what it is ([#352](https://github.com/sean-reid/jamstream/issues/352)) ([2573bec](https://github.com/sean-reid/jamstream/commit/2573bec6cf15e329b81a99b95b5d701eeb067520)), closes [#341](https://github.com/sean-reid/jamstream/issues/341)
* **packaging:** render Scoop manifests beside winget ([#358](https://github.com/sean-reid/jamstream/issues/358)) ([b5d9af3](https://github.com/sean-reid/jamstream/commit/b5d9af3a7282cc4e695c1ec337416a2c3511e3b8))


### Bug Fixes

* an install that fails leaves nothing behind ([#349](https://github.com/sean-reid/jamstream/issues/349)) ([77df618](https://github.com/sean-reid/jamstream/commit/77df61828b910fb78f60d30c6cc87dfbaabbd1a3))
* **audio-io:** the backend tells the truth about devices ([#359](https://github.com/sean-reid/jamstream/issues/359)) ([c4b6c32](https://github.com/sean-reid/jamstream/commit/c4b6c32c26055d3cf09069afaf5a3056b6bc0172))
* **client:** a GUI subsystem on Windows, with quiet child processes ([#344](https://github.com/sean-reid/jamstream/issues/344)) ([7682045](https://github.com/sean-reid/jamstream/commit/76820459a0d9aba985bbd587eeb4154494eca072))
* **client:** a provider error a musician can read ([#368](https://github.com/sean-reid/jamstream/issues/368)) ([e1b1186](https://github.com/sean-reid/jamstream/commit/e1b1186c314d692707a20da4f56735db79966fc3))
* **client:** bound the audio reopen loop ([#400](https://github.com/sean-reid/jamstream/issues/400)) ([c0c1ea7](https://github.com/sean-reid/jamstream/commit/c0c1ea7316a79cadbee6c68c1422954003ba624c))
* **client:** keep the build version out of the snapshot baselines ([#402](https://github.com/sean-reid/jamstream/issues/402)) ([f608a86](https://github.com/sean-reid/jamstream/commit/f608a86774ac01091cb5a72b0a19658b50340e1a))
* **client:** open the log with a banner so an empty file means healthy ([#348](https://github.com/sean-reid/jamstream/issues/348)) ([3fdad80](https://github.com/sean-reid/jamstream/commit/3fdad80c58bfef1bbfe4116b5f208df67303b6e6))
* **client:** size the audio ring from what the device delivers ([#355](https://github.com/sean-reid/jamstream/issues/355)) ([7756649](https://github.com/sean-reid/jamstream/commit/7756649c1e4efecfc4240f769156446fdde32be5)), closes [#323](https://github.com/sean-reid/jamstream/issues/323)
* **client:** store a credential the keychain refuses as a private file ([#346](https://github.com/sean-reid/jamstream/issues/346)) ([a4113ef](https://github.com/sean-reid/jamstream/commit/a4113efdbdc1fb2dae3cb6cd17a392c33743ef6a))
* **cli:** session records stop lying after any death ([#353](https://github.com/sean-reid/jamstream/issues/353)) ([7712d6e](https://github.com/sean-reid/jamstream/commit/7712d6e53edbada2708e757f9d372ccdf0776b28))
* **cli:** sweep must not close a session it never really looked for ([#401](https://github.com/sean-reid/jamstream/issues/401)) ([544cb1b](https://github.com/sean-reid/jamstream/commit/544cb1b86281c721958c79ae32189c694e2b966f))
* **cloud:** refuse or repair an exposed Windows state dir ([#351](https://github.com/sean-reid/jamstream/issues/351)) ([17f8ada](https://github.com/sean-reid/jamstream/commit/17f8ada41a80f8f42e792e4ef85e824a64c678a1))
* filenames that survive every filesystem and keep the musician's name ([#350](https://github.com/sean-reid/jamstream/issues/350)) ([cf0f561](https://github.com/sean-reid/jamstream/commit/cf0f561a21a45bad8e9abbf3aa36e7a3ca09088a))
* make the Windows install scripts survive first contact ([#319](https://github.com/sean-reid/jamstream/issues/319)) ([5b899bf](https://github.com/sean-reid/jamstream/commit/5b899bfb76254b42c47cf45b93992e630bbd145f))
* **protocol:** bind the handshake cookie to its init ([#372](https://github.com/sean-reid/jamstream/issues/372)) ([235708f](https://github.com/sean-reid/jamstream/commit/235708fdada4bad908cd8bb1ba05395cc062ea1d))
* say what actually shipped ([#399](https://github.com/sean-reid/jamstream/issues/399)) ([7944077](https://github.com/sean-reid/jamstream/commit/7944077b1cb9161e8c427f90fd14dfffb437a278))
* **session:** drain the avatar cache overshoot on duplicate inserts ([#316](https://github.com/sean-reid/jamstream/issues/316)) ([8a6fedd](https://github.com/sean-reid/jamstream/commit/8a6feddf2cfba2525a77a789bdc90421b81a9f67))
* the Windows papercuts the audit could fix from here ([#345](https://github.com/sean-reid/jamstream/issues/345)) ([9528f98](https://github.com/sean-reid/jamstream/commit/9528f984830245ba50e1b8aa837a090e7df51025))


### Performance Improvements

* **server:** drop the regex engine jamstreamd's log filter never needed ([#369](https://github.com/sean-reid/jamstream/issues/369)) ([bac60a1](https://github.com/sean-reid/jamstream/commit/bac60a1cb52348a060a697becd07b7eb971dfd18))

## [0.1.6](https://github.com/sean-reid/jamstream/compare/v0.1.5...v0.1.6) (2026-07-29)


### Features

* **broadcast:** drop --session-name and the caption it drew ([#281](https://github.com/sean-reid/jamstream/issues/281)) ([c8dea2e](https://github.com/sean-reid/jamstream/commit/c8dea2e2d9dada7d41ec0396d7b14dad1bf24b01))
* **client:** a record sheet and a lamp everyone can see ([#162](https://github.com/sean-reid/jamstream/issues/162)) ([d5af695](https://github.com/sean-reid/jamstream/commit/d5af695b512408efaba4c0d690749cdf6d00fe0c))
* **client:** a Takes screen that can fetch a take ([#303](https://github.com/sean-reid/jamstream/issues/303)) ([e2054e6](https://github.com/sean-reid/jamstream/commit/e2054e60dd40d0eb3b5d703f09e10e32bc9f0606))
* **client:** arm recording from the app, with the key in the keychain ([#220](https://github.com/sean-reid/jamstream/issues/220)) ([4340136](https://github.com/sean-reid/jamstream/commit/4340136c775ba8e96c9c988eb1839278a8dcf0c0))
* **client:** paint the window where a member has gone quiet ([#309](https://github.com/sean-reid/jamstream/issues/309)) ([3298a1e](https://github.com/sean-reid/jamstream/commit/3298a1ec68fc76b1b4582802efefd567135c8eca)), closes [#285](https://github.com/sean-reid/jamstream/issues/285)
* **client:** say the session is full instead of pretending to connect ([#170](https://github.com/sean-reid/jamstream/issues/170)) ([36487de](https://github.com/sean-reid/jamstream/commit/36487de91296dbdc22059856977202b5ac6afa89))
* **client:** show repeats and losses as two frame counts ([#305](https://github.com/sean-reid/jamstream/issues/305)) ([6c02f1a](https://github.com/sean-reid/jamstream/commit/6c02f1aa896a2c467fd99cf70e56cb4c6ab53cf2))
* **cli:** list and fetch the takes a session recorded ([#165](https://github.com/sean-reid/jamstream/issues/165)) ([40a5e85](https://github.com/sean-reid/jamstream/commit/40a5e852c8abea413d54c0893798e7371f4aa84b))
* **cli:** record a local session to disk with --record ([#161](https://github.com/sean-reid/jamstream/issues/161)) ([b615019](https://github.com/sean-reid/jamstream/commit/b6150192ca58632b2754bdaf22cb09b9d3656cba))
* **protocol:** count a repeated frame apart from a lost one ([#296](https://github.com/sean-reid/jamstream/issues/296)) ([61a4dd5](https://github.com/sean-reid/jamstream/commit/61a4dd5ffa4c1b7e38df8c430ac74389330ca8b3))
* **protocol:** let the roster say a member has gone quiet ([#292](https://github.com/sean-reid/jamstream/issues/292)) ([d2329a0](https://github.com/sean-reid/jamstream/commit/d2329a0ba7b8ccaebcb7794b8dc55af4bc1ad0d3))
* **server:** cloud sessions stream takes to the bucket ([#158](https://github.com/sean-reid/jamstream/issues/158)) ([fa6f2b2](https://github.com/sean-reid/jamstream/commit/fa6f2b296fc6285fc6eda6edbd28743071c0dba5))
* **server:** the wire message drives the recorder ([#154](https://github.com/sean-reid/jamstream/issues/154)) ([b2844fe](https://github.com/sean-reid/jamstream/commit/b2844fefdce4ff6f34b3ecff7652e9835ff90f74))


### Bug Fixes

* a musician joining a long take no longer punches a hole in the mix ([#241](https://github.com/sean-reid/jamstream/issues/241)) ([12657bc](https://github.com/sean-reid/jamstream/commit/12657bce5bc15d92113f3f18d42cb3e3c4ad5eb0))
* an avatar cannot panic the renderer, a 44.1 kHz device cannot play sharp ([#238](https://github.com/sean-reid/jamstream/issues/238)) ([a7e754b](https://github.com/sean-reid/jamstream/commit/a7e754b1658a1db73dcc104954b15c30e4cfc73d))
* **audio-io:** attempt the open at 48 kHz where the host reports the rate ([#256](https://github.com/sean-reid/jamstream/issues/256)) ([02cb80c](https://github.com/sean-reid/jamstream/commit/02cb80c40caa8a51947ecbd19fe72a0ffd0932b4)), closes [#242](https://github.com/sean-reid/jamstream/issues/242)
* **audio-io:** say where to set the rate when a device is refused ([#246](https://github.com/sean-reid/jamstream/issues/246)) ([b7a6761](https://github.com/sean-reid/jamstream/commit/b7a67612a42878432bfb8c3072375882a8740b9b))
* **broadcast:** hold a meter peak for a time, not a frame count ([#301](https://github.com/sean-reid/jamstream/issues/301)) ([28b8147](https://github.com/sean-reid/jamstream/commit/28b814735e270e3f31dd47cefc3b54a32551499d))
* **client:** make the app's own screens usable and honest ([#247](https://github.com/sean-reid/jamstream/issues/247)) ([4123b5f](https://github.com/sean-reid/jamstream/commit/4123b5ffb85a02eb3fdca28b57ea1ea4485af9a2))
* **client:** make the interface say what is actually true ([#273](https://github.com/sean-reid/jamstream/issues/273)) ([9796cb7](https://github.com/sean-reid/jamstream/commit/9796cb7b20c36462638a61bc252095081ac0cca3))
* **client:** say so when a retention choice is not being enforced ([#266](https://github.com/sean-reid/jamstream/issues/266)) ([ad27f04](https://github.com/sean-reid/jamstream/commit/ad27f0465f9858b196c4febb08711eb36b5616e1)), closes [#257](https://github.com/sean-reid/jamstream/issues/257)
* **client:** say why the audio device stopped, and stop slicing panels at their edges ([#294](https://github.com/sean-reid/jamstream/issues/294)) ([526c9cc](https://github.com/sean-reid/jamstream/commit/526c9cc373d2b45dd43963f743097cfcbe787c53))
* **cli:** price the recording a launch is arming ([#304](https://github.com/sean-reid/jamstream/issues/304)) ([3702cb5](https://github.com/sean-reid/jamstream/commit/3702cb53a1b6bc82e54f12140de3658e5c782173))
* **cli:** reject a WAV header with an unusable bit depth ([#255](https://github.com/sean-reid/jamstream/issues/255)) ([4b07371](https://github.com/sean-reid/jamstream/commit/4b073715bd4090e20756457e56c41b3934250b32))
* **cli:** stop the revocation story failing on a healthy session ([#274](https://github.com/sean-reid/jamstream/issues/274)) ([c751247](https://github.com/sean-reid/jamstream/commit/c751247e29a36565bc4988d6916ff3b4e2491d8a))
* **cloud:** ask AWS for unlimited CPU credits on burstable launches ([#270](https://github.com/sean-reid/jamstream/issues/270)) ([00ac631](https://github.com/sean-reid/jamstream/commit/00ac631f2d1b4cf4d8937a82a63fc7ab4394e775))
* **cloud:** corroborate a pid before trusting it, and check who owns the state dir ([#160](https://github.com/sean-reid/jamstream/issues/160)) ([16763aa](https://github.com/sean-reid/jamstream/commit/16763aa7638584c348b327b8c86b64f1bed56927)), closes [#92](https://github.com/sean-reid/jamstream/issues/92)
* **cloud:** keep every session's retention rule, not just the last one ([#250](https://github.com/sean-reid/jamstream/issues/250)) ([ff15f47](https://github.com/sean-reid/jamstream/commit/ff15f47a82dc81cc07835a8fe6b1afc19acb76af))
* **cloud:** make a dropped decision a compile error ([#290](https://github.com/sean-reid/jamstream/issues/290)) ([63a7e39](https://github.com/sean-reid/jamstream/commit/63a7e39cf32a598b137af2117b003df7afa742c1))
* **cloud:** the cost preview was quoting WAV mono for a stereo flac take ([#166](https://github.com/sean-reid/jamstream/issues/166)) ([0c57c52](https://github.com/sean-reid/jamstream/commit/0c57c5250b1e733cfae59f3e61009a4b3b1a2f82))
* **docs:** make the docs freshness gates able to fail ([#244](https://github.com/sean-reid/jamstream/issues/244)) ([e74ef46](https://github.com/sean-reid/jamstream/commit/e74ef4651eebe68562d32f998b0fe56e5fb06ddf))
* **protocol:** harden the handshake against an on-path attacker ([#168](https://github.com/sean-reid/jamstream/issues/168)) ([49e5186](https://github.com/sean-reid/jamstream/commit/49e5186b28d0009a98ad7f101905eda9279afca0)), closes [#50](https://github.com/sean-reid/jamstream/issues/50)
* **protocol:** make the error messages fragments that compose ([#288](https://github.com/sean-reid/jamstream/issues/288)) ([b1a2962](https://github.com/sean-reid/jamstream/commit/b1a2962dd18e0631f20df83e14c8ddd2f4ddfeeb))
* **security:** an untargetable limiter, and secrets out of Debug and URLs ([#194](https://github.com/sean-reid/jamstream/issues/194)) ([f9eb8be](https://github.com/sean-reid/jamstream/commit/f9eb8be4d5f6ffaa32bb80909956bfac7e092437))
* **session:** do not adopt a cookie we cannot answer with ([a6c68ff](https://github.com/sean-reid/jamstream/commit/a6c68ff4622f2268d5de06ceffbd99975352c5ec)), closes [#203](https://github.com/sean-reid/jamstream/issues/203)
* **session:** do not adopt a handshake cookie we cannot answer with ([#240](https://github.com/sean-reid/jamstream/issues/240)) ([a6c68ff](https://github.com/sean-reid/jamstream/commit/a6c68ff4622f2268d5de06ceffbd99975352c5ec))
* **stream:** give each encoder pipe its own writer ([#271](https://github.com/sean-reid/jamstream/issues/271)) ([7597fd9](https://github.com/sean-reid/jamstream/commit/7597fd9b0ae0a905426563862fda26e69873bd88))
* **stream:** keep a stream key out of a child's stderr ([#280](https://github.com/sean-reid/jamstream/issues/280)) ([affb7a4](https://github.com/sean-reid/jamstream/commit/affb7a4cd197301ea78f733811e71ba4a12808ec)), closes [#204](https://github.com/sean-reid/jamstream/issues/204)


### Performance Improvements

* **engine:** bench the tick the server actually runs ([#259](https://github.com/sean-reid/jamstream/issues/259)) ([4b6ef78](https://github.com/sean-reid/jamstream/commit/4b6ef78db745f54e801b4c17b704634dff0acbd7))
* the recorder taps broadcast audio, not the whole tick ([#221](https://github.com/sean-reid/jamstream/issues/221)) ([043a234](https://github.com/sean-reid/jamstream/commit/043a23411702b46a8cbdc29e98c541d1a9938fa8))

## [0.1.5](https://github.com/sean-reid/jamstream/compare/v0.1.4...v0.1.5) (2026-07-28)


### Features

* **cloud:** fail a token that cannot launch at the credential check ([#152](https://github.com/sean-reid/jamstream/issues/152)) ([c948825](https://github.com/sean-reid/jamstream/commit/c94882518c449c7a006758b17b061cebb650d8e1))


### Bug Fixes

* **cloud:** gzip ec2 user data, which outgrew the 16384-byte cap ([#149](https://github.com/sean-reid/jamstream/issues/149)) ([6cf4513](https://github.com/sean-reid/jamstream/commit/6cf451311a9f366fb2494a61879c3c748f6d6aed))
* **cloud:** install iptables when the boot image ships without it ([#151](https://github.com/sean-reid/jamstream/issues/151)) ([2bd11a4](https://github.com/sean-reid/jamstream/commit/2bd11a47dd53981a0d8582e3aba6ca4d5bc31efa))
* **cloud:** launch errors say which step was underway ([#153](https://github.com/sean-reid/jamstream/issues/153)) ([f04ec92](https://github.com/sean-reid/jamstream/commit/f04ec9257290db6c3718c8ac31288f7112867baf))

## [0.1.4](https://github.com/sean-reid/jamstream/compare/v0.1.3...v0.1.4) (2026-07-28)


### Features

* **cli:** shell completions, installed for you through homebrew ([#144](https://github.com/sean-reid/jamstream/issues/144)) ([7e17ae8](https://github.com/sean-reid/jamstream/commit/7e17ae8458ac94339e83ec7b52773b400e87b5a3))
* **cloud:** session recording storage and upload-aware teardown ([#140](https://github.com/sean-reid/jamstream/issues/140)) ([2627937](https://github.com/sean-reid/jamstream/commit/262793722c19611b26a6e6a15cb08aedbe453c43))
* **protocol:** add session recording control messages ([#137](https://github.com/sean-reid/jamstream/issues/137)) ([2a69052](https://github.com/sean-reid/jamstream/commit/2a6905296a7131222aa7d0fac7cce777797fb244))
* **server:** record the broadcast mix and stems to streaming FLAC ([6bfda7b](https://github.com/sean-reid/jamstream/commit/6bfda7b47726e8326855dfab1c2f0d95da19c366))
* **server:** record the broadcast mix and stems to streaming flac ([#142](https://github.com/sean-reid/jamstream/issues/142)) ([6bfda7b](https://github.com/sean-reid/jamstream/commit/6bfda7b47726e8326855dfab1c2f0d95da19c366))
* **site:** a windows uninstaller to pair with install.ps1 ([#146](https://github.com/sean-reid/jamstream/issues/146)) ([2d8b693](https://github.com/sean-reid/jamstream/commit/2d8b69337ce69f325bb380bac9d1cedd662a88fd))
* **site:** an uninstaller to pair with install.sh ([#145](https://github.com/sean-reid/jamstream/issues/145)) ([6312392](https://github.com/sean-reid/jamstream/commit/6312392711430a1200ad1e7dd9089d6e54a2abe5))


### Bug Fixes

* **cloud:** resolve the digitalocean boot image instead of pinning it ([#141](https://github.com/sean-reid/jamstream/issues/141)) ([180bc24](https://github.com/sean-reid/jamstream/commit/180bc2498f5c9d87f3349a12d2cbee330993a675))
* **cloud:** ship an arm64 server and refuse to launch without one ([#147](https://github.com/sean-reid/jamstream/issues/147)) ([601a83c](https://github.com/sean-reid/jamstream/commit/601a83cee8f378d5167f53b323de55847d1b580e))

## [0.1.3](https://github.com/sean-reid/jamstream/compare/v0.1.2...v0.1.3) (2026-07-28)


### Bug Fixes

* **ci:** freshen armed pull requests by commit count, not BEHIND ([#136](https://github.com/sean-reid/jamstream/issues/136)) ([fd74f8a](https://github.com/sean-reid/jamstream/commit/fd74f8af1ce4cef194cbddb223bfae4885354b62))
* **cli:** a loopback session must not claim a LAN address ([#135](https://github.com/sean-reid/jamstream/issues/135)) ([eb307f8](https://github.com/sean-reid/jamstream/commit/eb307f8bb773f991a7920b26ac28f422ecae947d))
* **client:** settings becomes a drawer that fits the window ([#131](https://github.com/sean-reid/jamstream/issues/131)) ([b8b735a](https://github.com/sean-reid/jamstream/commit/b8b735a2a410ff3c1b1d517ce29593ca179c6c17))
* **client:** stop the test binaries reading the real keychain ([#119](https://github.com/sean-reid/jamstream/issues/119)) ([f3cd9b0](https://github.com/sean-reid/jamstream/commit/f3cd9b0c6abc350092ec3d9a3a5bb83e91cf1c32))
* **cli:** let a local session bind an address from the environment ([#134](https://github.com/sean-reid/jamstream/issues/134)) ([040efc0](https://github.com/sean-reid/jamstream/commit/040efc02be8b955e6777bc697b9c36178f66b11f))
* **cloud:** a region fact that is absent is neither zero nor fatal ([#120](https://github.com/sean-reid/jamstream/issues/120)) ([c907238](https://github.com/sean-reid/jamstream/commit/c907238debedf29ebd8a87c51dba30022173e13e))
* **cloud:** grant the security group permissions AWS launches need ([#118](https://github.com/sean-reid/jamstream/issues/118)) ([9f59e6c](https://github.com/sean-reid/jamstream/commit/9f59e6c81cad8573cf4f539fa5352914c0e8f013)), closes [#114](https://github.com/sean-reid/jamstream/issues/114)
* **cloud:** hold the closed port instead of hoping nobody takes it ([#109](https://github.com/sean-reid/jamstream/issues/109)) ([aa44ace](https://github.com/sean-reid/jamstream/commit/aa44acecbd4a1c1314f851e97d00881a3e8f1bba))
* **cloud:** make the local dead man's switch fail closed ([#130](https://github.com/sean-reid/jamstream/issues/130)) ([4a71166](https://github.com/sean-reid/jamstream/commit/4a7116645661e211ab8f654523e5b14747d8fcf4))
* **cloud:** offer loopback alongside the LAN address in local invites ([#132](https://github.com/sean-reid/jamstream/issues/132)) ([afba727](https://github.com/sean-reid/jamstream/commit/afba7273d20fee6e3e59317b0f496749dc05b0ef))
* **server:** let jamstreamd be told which address to listen on ([#128](https://github.com/sean-reid/jamstream/issues/128)) ([da6b92a](https://github.com/sean-reid/jamstream/commit/da6b92a32c0aba4e5eee856cc7731fd6d8ff6b08))

## [0.1.2](https://github.com/sean-reid/jamstream/compare/v0.1.1...v0.1.2) (2026-07-28)


### Features

* app icon ([#22](https://github.com/sean-reid/jamstream/issues/22)) ([8481602](https://github.com/sean-reid/jamstream/commit/8481602a7c6c7b56e8dc69ab2799cc0a0a169e69))
* audio device layer ([3285c7f](https://github.com/sean-reid/jamstream/commit/3285c7f366edce60cd46d1d97af170818fd3ec5e))
* audio engine ([bf89d11](https://github.com/sean-reid/jamstream/commit/bf89d111ec2c27105cbc861aee139f1a234a5aef))
* avatars in the app, with mtu-safe chunks ([#28](https://github.com/sean-reid/jamstream/issues/28)) ([a85ebbf](https://github.com/sean-reid/jamstream/commit/a85ebbf53ba07c44cd9f832f0e56b4381d39d010))
* aws provider ([1d1c98e](https://github.com/sean-reid/jamstream/commit/1d1c98ef25dd0d43e675069beb72e539e39b52dc))
* broadcast card renderer ([#7](https://github.com/sean-reid/jamstream/issues/7)) ([d825485](https://github.com/sean-reid/jamstream/commit/d825485dc8939ad0eb0147339bdd0a01d470cb71))
* broadcast mix controls and host audition ([7223bef](https://github.com/sean-reid/jamstream/commit/7223bef6381d913890c3d420e1ce5a9b775214c7))
* capture-pacing drift compensation ([b7b9d98](https://github.com/sean-reid/jamstream/commit/b7b9d985e24df7a8afd90d035b1a55915e2d79d7))
* **client:** pick an avatar from a file and fit it automatically ([#97](https://github.com/sean-reid/jamstream/issues/97)) ([b628f03](https://github.com/sean-reid/jamstream/commit/b628f03b972157efa4f4f2d14d43257f36b7f4eb))
* cloud error detail, gcp pagination and pricing, runtime ami resolution ([6406aec](https://github.com/sean-reid/jamstream/commit/6406aecdac8757ee303b0f4e50b581284323956e))
* cloud provisioning core ([7196f2d](https://github.com/sean-reid/jamstream/commit/7196f2d25faf8b7a452c35fb3410725b7165418e))
* desktop client interface ([4cf59df](https://github.com/sean-reid/jamstream/commit/4cf59df3889047fd79ff9e7fcda656de9427961d))
* deterministic simulation substrate ([5c0e839](https://github.com/sean-reid/jamstream/commit/5c0e839492983813b76020fee8c66d9cc639b1f3))
* digitalocean provider ([3fac846](https://github.com/sean-reid/jamstream/commit/3fac846987fc151b12835cdcdb98cf0f8d84719c))
* gcp provider ([879748d](https://github.com/sean-reid/jamstream/commit/879748d3ffc4d3b0cdc1419610ec73a92109943e))
* hard session cap for local mode ([#2](https://github.com/sean-reid/jamstream/issues/2)) ([f518f8a](https://github.com/sean-reid/jamstream/commit/f518f8a6447c8dfd7ccb58a2bc589d978b6554e7))
* jamstream cli ([e630e13](https://github.com/sean-reid/jamstream/commit/e630e13290f2579d0ab891ceb8bc47727ff4442c))
* jamstreamd session server ([dcac5e1](https://github.com/sean-reid/jamstream/commit/dcac5e1682a24a22d01fe96fbfaadcd3722408cc))
* live client runtime ([adc38e6](https://github.com/sean-reid/jamstream/commit/adc38e63e7060136ba0f0e3b1c6ef9125adc283c))
* local is the default way to host ([34c10fa](https://github.com/sean-reid/jamstream/commit/34c10fa4180af5b00a2bc9130d9ff16a18a8484f))
* local session mode ([ca25bb3](https://github.com/sean-reid/jamstream/commit/ca25bb3bd73e77c2b4f13220a01ff53478e7d3a4))
* native gcp service-account auth ([2c15528](https://github.com/sean-reid/jamstream/commit/2c1552884ea7e4afb3e4c68aa9b641a0063c33b4))
* object storage and the recording cost model ([#38](https://github.com/sean-reid/jamstream/issues/38)) ([7eef25e](https://github.com/sean-reid/jamstream/commit/7eef25e577956c84cd8d2fcf5b994b2e42d4c143))
* one line install and a downloads page ([#6](https://github.com/sean-reid/jamstream/issues/6)) ([4005456](https://github.com/sean-reid/jamstream/commit/40054565f51367ebfe6714cc15ef749e0dd8672c))
* package manager manifests ([#27](https://github.com/sean-reid/jamstream/issues/27)) ([4d7e469](https://github.com/sean-reid/jamstream/commit/4d7e469e01360f3af910026752dbaef2549998c5))
* polite http layer for provider implementations ([3f551d8](https://github.com/sean-reid/jamstream/commit/3f551d806fa5ca8a7719d7a06a504d07a304068c))
* real hosting from the app ([#5](https://github.com/sean-reid/jamstream/issues/5)) ([cb4ad44](https://github.com/sean-reid/jamstream/commit/cb4ad4440d969dbb172bce872905b4189be124a0))
* session cores ([4ab7310](https://github.com/sean-reid/jamstream/commit/4ab7310845e0b78943cada27b5361aa66823de7b))
* session wire protocol ([2578a7f](https://github.com/sean-reid/jamstream/commit/2578a7feb419ba0fd276204c0a7f8fe5e3a7e790))
* signed release artifacts ([#3](https://github.com/sean-reid/jamstream/issues/3)) ([2331cd6](https://github.com/sean-reid/jamstream/commit/2331cd6530bdb3af9b6cc2d0dd144ff55a46816d))
* stats reporting, handshake retry, and protocol polish ([e1d4bb0](https://github.com/sean-reid/jamstream/commit/e1d4bb0a6efe7f174545f68950eb97e555f0cf82))
* stream mix panel and host audition ([#20](https://github.com/sean-reid/jamstream/issues/20)) ([ccb4830](https://github.com/sean-reid/jamstream/commit/ccb48302eb06ac1c0b8ee62bc454a3f75e887e4c))
* windows exclusive mode audio ([#37](https://github.com/sean-reid/jamstream/issues/37)) ([7683213](https://github.com/sean-reid/jamstream/commit/7683213c87f3a68fc0736758b2f0e0a321d0384c))


### Bug Fixes

* accept a base64 or raw notarization key ([#19](https://github.com/sean-reid/jamstream/issues/19)) ([690a409](https://github.com/sean-reid/jamstream/commit/690a4093fe177f72ca508133e082d65033add3ec))
* aws cost preview understated the bill by half ([f3e1d1e](https://github.com/sean-reid/jamstream/commit/f3e1d1ecfd04184afdc27ade1ef13724b24d2b94))
* beta releases resolve as latest ([#17](https://github.com/sean-reid/jamstream/issues/17)) ([4c200b1](https://github.com/sean-reid/jamstream/commit/4c200b1e7d8a6c43f1458918516c57f8c6dddcc3))
* **ci:** build release artifacts from the tag, not from main ([#74](https://github.com/sean-reid/jamstream/issues/74)) ([4853579](https://github.com/sean-reid/jamstream/commit/4853579c14fbc351b37bc624f51c62f82d1f84c3))
* **ci:** let release-please update Cargo.lock with the version bump ([#105](https://github.com/sean-reid/jamstream/issues/105)) ([e5d2daf](https://github.com/sean-reid/jamstream/commit/e5d2daff734cce0551425384942425c84fe246a1))
* **ci:** refresh Cargo.lock on the release branch after the bump ([#111](https://github.com/sean-reid/jamstream/issues/111)) ([973259d](https://github.com/sean-reid/jamstream/commit/973259dcf65410d5f313e70aff383e43cc12b670))
* **ci:** revert the rust release type, it breaks release-please ([#112](https://github.com/sean-reid/jamstream/issues/112)) ([a568159](https://github.com/sean-reid/jamstream/commit/a568159ddc431bd63d249f2cc95d662d0e41e946))
* **ci:** unbreak main, then remove the blind spot that broke it ([#99](https://github.com/sean-reid/jamstream/issues/99)) ([8c9c140](https://github.com/sean-reid/jamstream/commit/8c9c140568d1eee8dbabec814f4c065a12f6f960))
* **client:** free the seat when an invite is revoked ([#110](https://github.com/sean-reid/jamstream/issues/110)) ([b18401b](https://github.com/sean-reid/jamstream/commit/b18401b733fc12b239f9ddd02957f902bbf15cbb))
* **client:** keep the fader clear of the member name at narrow widths ([#85](https://github.com/sean-reid/jamstream/issues/85)) ([d70d359](https://github.com/sean-reid/jamstream/commit/d70d359c35fecd8dea015a4784b7a6cfab0ff6ec))
* **cli:** keep private state out of /tmp and off symlinks ([#80](https://github.com/sean-reid/jamstream/issues/80)) ([006d693](https://github.com/sean-reid/jamstream/commit/006d693cae7be356dbee00da915e40032da62528))
* **cli:** keep session keys out of Debug and off disk once a session ends ([#88](https://github.com/sean-reid/jamstream/issues/88)) ([cd80fa0](https://github.com/sean-reid/jamstream/commit/cd80fa0b067427c46eeefc19fab05decdd369b42))
* **cli:** validate the artifact pair and keep it out of the boot script ([#87](https://github.com/sean-reid/jamstream/issues/87)) ([c798309](https://github.com/sean-reid/jamstream/commit/c7983096080a9acc8d31947d4895dd6d118e8267))
* **cloud:** check process identity before killing a pid on unix ([#77](https://github.com/sean-reid/jamstream/issues/77)) ([087dfd8](https://github.com/sean-reid/jamstream/commit/087dfd8f730e6833b14dc76b5cb0535b026e86ae))
* **cloud:** honour --max-hours on GCP and stop leaving stopped VMs behind ([#82](https://github.com/sean-reid/jamstream/issues/82)) ([323444f](https://github.com/sean-reid/jamstream/commit/323444f9b99b2bfc37c5a622d83c793318ce23d3))
* **cloud:** make the local registry survive a second process and a bad byte ([#89](https://github.com/sean-reid/jamstream/issues/89)) ([a2bc3aa](https://github.com/sean-reid/jamstream/commit/a2bc3aa9d991bf96d8321aa3a1ab04979bdfa114))
* jitter buffer diverges permanently under slow-clock drift ([a432db1](https://github.com/sean-reid/jamstream/commit/a432db1235fa41b8d583e1d31aa65fa9bc7dacf0))
* jitter buffer heals unreconcilable playout positions ([#26](https://github.com/sean-reid/jamstream/issues/26)) ([f64cbd3](https://github.com/sean-reid/jamstream/commit/f64cbd3ec990f3aa36b2f06e238e862970d91bb1))
* notarize the dmg, not just the app inside it ([#23](https://github.com/sean-reid/jamstream/issues/23)) ([32cdc52](https://github.com/sean-reid/jamstream/commit/32cdc52a2736da52b5a982754562424c32b244a0))
* **protocol:** build the reject bench key the way the server does ([#108](https://github.com/sean-reid/jamstream/issues/108)) ([49dd9e0](https://github.com/sean-reid/jamstream/commit/49dd9e0a3ff5f34374dc4e372a23d82052e7acd8))
* **protocol:** hold frames outside the receive window instead of dropping them ([#83](https://github.com/sean-reid/jamstream/issues/83)) ([edd874a](https://github.com/sean-reid/jamstream/commit/edd874a954ab81c0e3474acc10ce54aaa3ebc0c9))
* **session:** keep the handshake state when a response fails to verify ([#95](https://github.com/sean-reid/jamstream/issues/95)) ([df8932a](https://github.com/sean-reid/jamstream/commit/df8932a133d0570c7cc1b30316ebb012017b5d07))
* **session:** reap a connection whose control link has given up ([#102](https://github.com/sean-reid/jamstream/issues/102)) ([fe9ca30](https://github.com/sean-reid/jamstream/commit/fe9ca30c98a0fb8f0994a1704e95835afc625346))
* windows local sessions shut down gracefully and safely ([#33](https://github.com/sean-reid/jamstream/issues/33)) ([d5645e2](https://github.com/sean-reid/jamstream/commit/d5645e25ea71138f74c4299ef6ea774fb58ffe35))


### Performance Improvements

* **session:** encode the broadcast frame once, not once per listener ([#78](https://github.com/sean-reid/jamstream/issues/78)) ([61f4168](https://github.com/sean-reid/jamstream/commit/61f41684879c345e51ed21918a183804cd054989))

## [0.1.1-beta](https://github.com/sean-reid/jamstream/compare/v0.1.0...v0.1.1-beta) (2026-07-27)


### Features

* audio device layer ([3285c7f](https://github.com/sean-reid/jamstream/commit/3285c7f366edce60cd46d1d97af170818fd3ec5e))
* audio engine ([bf89d11](https://github.com/sean-reid/jamstream/commit/bf89d111ec2c27105cbc861aee139f1a234a5aef))
* aws provider ([1d1c98e](https://github.com/sean-reid/jamstream/commit/1d1c98ef25dd0d43e675069beb72e539e39b52dc))
* broadcast card renderer ([#7](https://github.com/sean-reid/jamstream/issues/7)) ([d825485](https://github.com/sean-reid/jamstream/commit/d825485dc8939ad0eb0147339bdd0a01d470cb71))
* broadcast mix controls and host audition ([7223bef](https://github.com/sean-reid/jamstream/commit/7223bef6381d913890c3d420e1ce5a9b775214c7))
* capture-pacing drift compensation ([b7b9d98](https://github.com/sean-reid/jamstream/commit/b7b9d985e24df7a8afd90d035b1a55915e2d79d7))
* cloud error detail, gcp pagination and pricing, runtime ami resolution ([6406aec](https://github.com/sean-reid/jamstream/commit/6406aecdac8757ee303b0f4e50b581284323956e))
* cloud provisioning core ([7196f2d](https://github.com/sean-reid/jamstream/commit/7196f2d25faf8b7a452c35fb3410725b7165418e))
* desktop client interface ([4cf59df](https://github.com/sean-reid/jamstream/commit/4cf59df3889047fd79ff9e7fcda656de9427961d))
* deterministic simulation substrate ([5c0e839](https://github.com/sean-reid/jamstream/commit/5c0e839492983813b76020fee8c66d9cc639b1f3))
* digitalocean provider ([3fac846](https://github.com/sean-reid/jamstream/commit/3fac846987fc151b12835cdcdb98cf0f8d84719c))
* gcp provider ([879748d](https://github.com/sean-reid/jamstream/commit/879748d3ffc4d3b0cdc1419610ec73a92109943e))
* hard session cap for local mode ([#2](https://github.com/sean-reid/jamstream/issues/2)) ([f518f8a](https://github.com/sean-reid/jamstream/commit/f518f8a6447c8dfd7ccb58a2bc589d978b6554e7))
* jamstream cli ([e630e13](https://github.com/sean-reid/jamstream/commit/e630e13290f2579d0ab891ceb8bc47727ff4442c))
* jamstreamd session server ([dcac5e1](https://github.com/sean-reid/jamstream/commit/dcac5e1682a24a22d01fe96fbfaadcd3722408cc))
* live client runtime ([adc38e6](https://github.com/sean-reid/jamstream/commit/adc38e63e7060136ba0f0e3b1c6ef9125adc283c))
* local is the default way to host ([34c10fa](https://github.com/sean-reid/jamstream/commit/34c10fa4180af5b00a2bc9130d9ff16a18a8484f))
* local session mode ([ca25bb3](https://github.com/sean-reid/jamstream/commit/ca25bb3bd73e77c2b4f13220a01ff53478e7d3a4))
* native gcp service-account auth ([2c15528](https://github.com/sean-reid/jamstream/commit/2c1552884ea7e4afb3e4c68aa9b641a0063c33b4))
* one line install and a downloads page ([#6](https://github.com/sean-reid/jamstream/issues/6)) ([4005456](https://github.com/sean-reid/jamstream/commit/40054565f51367ebfe6714cc15ef749e0dd8672c))
* polite http layer for provider implementations ([3f551d8](https://github.com/sean-reid/jamstream/commit/3f551d806fa5ca8a7719d7a06a504d07a304068c))
* real hosting from the app ([#5](https://github.com/sean-reid/jamstream/issues/5)) ([cb4ad44](https://github.com/sean-reid/jamstream/commit/cb4ad4440d969dbb172bce872905b4189be124a0))
* session cores ([4ab7310](https://github.com/sean-reid/jamstream/commit/4ab7310845e0b78943cada27b5361aa66823de7b))
* session wire protocol ([2578a7f](https://github.com/sean-reid/jamstream/commit/2578a7feb419ba0fd276204c0a7f8fe5e3a7e790))
* signed release artifacts ([#3](https://github.com/sean-reid/jamstream/issues/3)) ([2331cd6](https://github.com/sean-reid/jamstream/commit/2331cd6530bdb3af9b6cc2d0dd144ff55a46816d))
* stats reporting, handshake retry, and protocol polish ([e1d4bb0](https://github.com/sean-reid/jamstream/commit/e1d4bb0a6efe7f174545f68950eb97e555f0cf82))


### Bug Fixes

* aws cost preview understated the bill by half ([f3e1d1e](https://github.com/sean-reid/jamstream/commit/f3e1d1ecfd04184afdc27ade1ef13724b24d2b94))
* jitter buffer diverges permanently under slow-clock drift ([a432db1](https://github.com/sean-reid/jamstream/commit/a432db1235fa41b8d583e1d31aa65fa9bc7dacf0))
