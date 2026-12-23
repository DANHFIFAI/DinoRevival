# DinoRevival
Yeahhh
name: Build mod
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Chuan bi Forge MDK va ma nguon
        run: |
          base64 -d <<'END' | tar -xJ
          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
          END
          curl -fsSL -o mdk.zip https://maven.minecraftforge.net/net/minecraftforge/forge/1.20.1-47.3.0/forge-1.20.1-47.3.0-mdk.zip
          unzip -q mdk.zip -d mdk
          rm -rf mdk/src
          cp -r src mdk/src
          pip install pillow
          python3 gen.py
          sed -i 's/^mod_id=.*/mod_id=dinorevival/; s/^mod_group_id=.*/mod_group_id=com.dinorevival/' mdk/gradle.properties
      - name: Build
        run: |
          cd mdk
          chmod +x gradlew
          ./gradlew build --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: dinorevival-jar
          path: mdk/build/libs/*.jar

