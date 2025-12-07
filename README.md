# FII-BachelorThesis
<p align="center">
  <img src="https://github.com/FrentescuCezar/FIIPractic_Bytex/blob/main/Poketex/03-frontend/poketex/src/Images/PublicImages/Pokytex-2.png" width=500 title="Poketex">
</p>

# Poketex

Poketex is a web platform that provides users with tools to generate and interact with Pokémon characters created through AI. It is the result of a bachelor's thesis from the Faculty of Computer Science in Iași and an extension of a project that won at FIIPractic. Link to the [paper](https://drive.google.com/file/d/1Y5UpqZdQTxSfG8lrnkKJ85DhHBkvWETI/view?usp=drive_link).

## Features

### Community and Engagement
- **Main Page**: Showcases the most popular Pokémon and includes search functionality with pagination.

|                                          Home                                                            |
| ---------------------------------------------------------------------------------------------------- |
| <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/1.png" width="500"></div> |

- **Rating and Comments**: Users can rate ⭐⭐⭐⭐⭐ and comment on each Pokémon.

### MonBuilder: AI-Based Pokémon Creation
- **MonBuilder**: An AI-based Pokémon creation tool where users can specify a prompt describing how the Pokémon should look, a negative prompt for excluding certain elements, a seed for precise and consistent generation, and the number of steps to control processing intensity.

|                                          MonBuilder                                                            |
| ---------------------------------------------------------------------------------------------------- |
| <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/2.png" width="500"></div> |

- **PokePaint**: A drawing interface where users can sketch their ideas and the AI interprets these sketches to generate a Pokémon image.
  - *Paint*: Real-time canvas with draw/erase, color and brush-size selection, undo/redo, and image uploading.
  - *ControlNet integration*: Enhances image uploads by transforming them into pencil sketches with the "control_v11p_sd15s2_lineart_anime" preprocessor.
  - *NSFWJS*: Ensures content is safe-for-work by testing images for explicit or malicious content.

|                       Paint Components                        |                      NSFWJS (Adult Content Filtering)                       |                     Image Uploading with ControlNet Preprocessing                        |
| ------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------- |
| <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/3.5.png" width="500"></div> | <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/3.png" width="500"></div> | <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/4.png" width="500"></div> |

- **StickPose**: A stickman editor that allows the user to pose figures with adjustable joints. Depth maps and image segmentation are used to add and layer objects, creating a scene for the AI to interpret.
  - Allows adding or removing any stickman from the scene.
  - Users can add objects to the scene.
  - Stickmen and objects can be moved forward or backward in the scene.
  - Offers settings to adjust how much the pose affects the generated image.
  - Includes a function to save and load poses to/from a database.

|                       StickPose examples                        |                      Image Generation                       |                     Saved Poses                       |
| ------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------- |
| <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/5.2.gif" width="400"></div> | <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/5.4.png" width="700"></div> | <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/5.5.png" width="300"></div> |

|                       Technologies for Image Segmentation                        |                     DepthMaps Objects Menu                       |                     Overlapping the Generation with Objects                       |
| ------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------- |
| <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/11.png" width="500"></div> | <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/Picture1.png" width="500"></div> | <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/9.png" width="500"></div> |

- **ChatGPT Integration**: Using the ChatGPT API and the prompt provided for the Pokémon, the system generates a name and a backstory for each character.

|                                          LLM Generated Text                                                            |
| ---------------------------------------------------------------------------------------------------- |
| <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/7.png" width="300"></div> |

### User Profiles and Pokémon Database
- **Profiles**: Users have profiles where their generated Pokémon are displayed with unique names and stories.
- **Breeding**: Users can combine two Pokémon — one from their collection and another from their own or another user's collection.

|              User Profile              |              Breeding              |
| ---------------------------------- | ---------------------------------- |
| <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/6.2.png" width="300"></div> | <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/6.1.png" width="500"></div> |

- **Pokémon Pages**: Each Pokémon has a dedicated page featuring its story, attributes, and community ratings.

|                                          Pokémon                                                            |
| ---------------------------------------------------------------------------------------------------- |
| <div style="display: flex; justify-content: center;"><img src="https://github.com/FrentescuCezar/FII-BachelorThesis/blob/main/Screenshots/8.png" width="300"></div> |

## AI Models & Technologies

**Frontend**
- React — [React official website](https://react.dev/)
- Konva-React — [Konva-React official website](https://konvajs.org/)
- TypeScript — [TypeScript official website](https://www.typescriptlang.org/)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a7/React-icon.svg/1200px-React-icon.svg.png" width="70"/>

**Backend**
- Java Spring Boot — [Spring official website](https://spring.io/)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/44/Spring_Framework_Logo_2018.svg/1280px-Spring_Framework_Logo_2018.svg.png" width="200">

**Database**
- PostgreSQL — [PostgreSQL official website](https://www.postgresql.org/)

<img src="https://www.turnkeylinux.org/files/images/postgresql-logo-for-blog.png" width="200"/>

**Stable Diffusion with LoRA and ControlNet**
- Art generation is powered by models and tools used by the project:
  - Stable Diffusion checkpoint: https://civitai.com/models/23900/anylora-checkpoint
  - Stable Diffusion LoRA: https://civitai.com/models/5115/pokemon-lora-ken-sugimori-style-for-fakemon-and-characters
  - ControlNet preprocessor: https://huggingface.co/lllyasviel/control_v11p_sd15s2_lineart_anime
- The Stable Diffusion module utilizes the Automatic1111 web UI REST API: https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/API

**Other AIs used**
- NSFWJS library to check the content of uploaded images: https://github.com/infinitered/nsfwjs
- IS-NET for image segmentation: https://arxiv.org/abs/2108.12382
- ZoeDepth for creating depth maps used in the editor: https://github.com/isl-org/ZoeDepth

**ChatGPT**
- The name and description of each Pokémon are automatically generated using the ChatGPT (gpt-3.5-turbo) model: https://github.com/PlexPt/chatgpt-java

**Security**
- Authentication and user management are handled by Okta using OAuth 2.0: https://developer.okta.com/

## Acknowledgements

- Bytex for organizing the "Java in the World of Microservices" training (Trainers: Alexandru Cretu, Cristian Danila)
- Justin Pinkney for the art generation model
- Automatic1111 for the Stable Diffusion API
- PlexPt for the ChatGPT connections
- Okta for providing user authentication and management
