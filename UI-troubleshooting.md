### Drawn images look darker in semi-transparent areas

If you have an image which, when drawn, looks like this:

![image](https://github.com/ac-custom-shaders-patch/acc-lua-sdk/assets/3996502/bb03ef00-e774-4f43-99b9-b39309668ea1)

instead of this:

![image](https://github.com/ac-custom-shaders-patch/acc-lua-sdk/assets/3996502/692265ba-1e46-440e-8b18-4cc0f2f69f9e)

simply surround drawing with `ui.beginPremultipliedAlphaTexture()`/`ui.endPremultipliedAlphaTexture()`, as it is a good sign you’re dealing with image with premultiplied alpha.