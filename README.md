

<p align="center">
  <a href="https://www.instagram.com/yukari_dev" target="_blank">
    <img src="https://img.shields.io/badge/INSTAGRAM-101010?style=for-the-badge&logo=instagram&logoColor=E4405F" />
  </a>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&pause=1000&color=38BDF8&center=true&vCenter=true&width=600&lines=int+main()+%7B+render_frame();+return+0;+%7D;Crafting+custom+rendering+pipelines...;Exploring+low-level+performance+%26+architecture.;" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="./githubGIF.gif" width="100%" alt="Banner GIF" />
</p>

```c
/* ============================================================================
 *  YUKARI // ENGINE CORE & RENDERING ARCHITECTURE
 * ============================================================================ */

#include <stdio.h>
#include <vulkan/vulkan.h>

typedef struct {
    const char *primary_stack[3];
    const char *graphics_apis[2];
    const char *philosophies[2];
} Developer;

int main(void) {
    GraphicsProgrammer selfInfo = {
        .primary_stack = {"C", "C++", "Python"},
        .graphics_apis = {"OpenGL", "Vulkan / Native Pipelines"},
        .philosophies  = {"Modularity", "Zero-Cost Abstractions"},
        .location      = {"1337 UMP6P"}
    };
    VkResult result = vkCreateDeveloper(neovim, &selfInfo, nullptr, &yukari);
    if(result != VK_SUCCESS)
      throw std::runtime_error("try again.");
    
    return EXIT_SUCCESS;
}
```
