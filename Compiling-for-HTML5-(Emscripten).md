# Compiling for HTML5 with Emscripten

## Work for all platforms


### 1. Clone Supernova project

#### For Linux or OSX:

Execute in terminal:

```git clone https://github.com/Deslon/Supernova.git```

#### For Windows:

On GitHub, navigate to the main page of the repository.

Under your repository name, click **Clone or download**.

### 2. Download Emscripten

Download from: https://kripken.github.io/emscripten-site/docs/getting_started/downloads.html

You can choose any destination folder in your computer.

### 3. Install Emscripten

Follow instructions depending of your platform:

https://kripken.github.io/emscripten-site/docs/getting_started/downloads.html#installation-instructions

### 4. Compile Supernova

Go to directory: ```<any_dir>/Supernova/workspaces/emscripten/```

Execute in terminal:

```<emscripten_dir>/emmake make -j 8```

When finished you can see generated **.js** and **.html** files. You can open with any browser. 