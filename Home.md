Welcome to the areto-ui wiki!


## Remember

```
cd Android/Sdk/tools

# Generate a new abs
./android create avd --name Android511 --target android-22 --abi armeabi-v7a
./android create avd --name Android422 --target android-17 --abi armeabi-v7a

# Launch the emulator with a specific abs
ionic emulate android --target=Android511

```