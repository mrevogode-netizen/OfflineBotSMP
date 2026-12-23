# Offline Bot SMP (stage 1, Minecraft 26.3)

Not yet compiled against Minecraft. Core economy and bot logic were tested with plain Java.

## Working features in this stage
World border on new worlds, saved balances, /bal /balance /pay /baltop /shop
/sell hand /sell all /bot list /bot info, 50 chat-and-economy bots, config file.

## Build on a PC
1. Install JDK 25 and Gradle 9.7.1.
2. In this folder run: gradle wrapper --gradle-version 9.7.1
3. Run: gradlew build        (Mac/Linux: ./gradlew build)
4. The jar is build/libs/OfflineBotSMP.jar

## Build without a PC setup (GitHub)
Upload the project to a GitHub repository (keep the .github folder), open the
Actions tab, open the finished "build" run and download the OfflineBotSMP artifact.

## Install
Install Fabric Loader 0.19.5 for 26.3, then put Fabric API and OfflineBotSMP.jar in mods/.
