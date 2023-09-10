# Introduction to Angular Workshop - exercises and walkthroughs

**with Andrei Antal (contact me at: [antal.a.andrei@gmail.com](mailto:antal.a.andrei@gmail.com))**

The starter project we’re going to use was created using the [Angular CLI](https://cli.angular.io/). This tool allows us to quickly scaffold an Angular project that’s ready to build upon. The sample project uses `Angular 16`.

## 1. Environment

Make sure you have Node installed on your machine (`Node` version >= `16` and `npm` >= `8`).
If not, install node and follow the instructions from [their homepage](https://nodejs.org/en/download/) and make sure you choose the version corresponding to you machine.

## 2. Installing the Angular CLI

Open your terminal/command prompt application and install the Angular CLI globally because it will allow us to access the `ng` command from anywhere.

- Run the following command:

```
npm install -g @angular/cli
```

To check if the tool installed correctly, type in the following command to output the version:

```
ng --version
```

## 3. Get the code and install the dependencies

Navigate to your work folder and clone the git repository.

- Run the following command

```
git clone https://github.com/andrei-antal/db_ng_intro_ws.git
```

- Navigate to the project folder

```
cd db_ng_intro_ws
```

- After you've navigated to the project folder, install project dependencies using the following command:

```
npm install
```

- If the installation terminated without errors, you can now start the application by running the following command:

```
ng serve
```

This will start a local development server with live reload options (Every time you change the code and save a file, the app will automatically restart). Open the browser and navigate to the following address: [http://localhost:4200](http://localhost:4200). If you see the following start page, congratulations, you’re all set!

[[/images/image_0_0.png]]

### RESOURCES

[Angular CLI documentation](https://angular.io/cli)

### SLIDES 

- [Components and Modules](https://drive.google.com/file/d/1_wyGqGboU8mHzSqvvYsC00rMj6iOB7Bh/view?usp=sharing)
- [Services](https://drive.google.com/file/d/1jKp1m1CcIBFIekELKytgq__6jzvH4Dtg/view?usp=sharing)
- [Observables and RxJS](https://slides.com/andreiantal/rxjs-intro-reactive-progr)
- [HTTP](https://drive.google.com/file/d/1WuysKBqLG5vHIbCdIGEF1ifgPBGvdWIl/view?usp=sharing)
- [Routing](https://drive.google.com/file/d/1QliEBGHFQjLRPU5z0zD97mJdLAxkWkWI/view?usp=sharing)
- [Forms](https://drive.google.com/file/d/1F26649cdSsaxNswOXE-y4sXLYLqyARyH/view?usp=sharing)

### WORKSHOP CONTENTS
- [0. Project Setup](https://github.com/andrei-antal/db_ng_intro_ws/wiki/0.-Project-setup)
- [1. Components](https://github.com/andrei-antal/db_ng_intro_ws/wiki/1.-Components)
  - [1.1 Your first component](https://github.com/andrei-antal/db_ng_intro_ws/wiki/1.-Components#11-your-first-component)
  - [1.2 Bindings](https://github.com/andrei-antal/db_ng_intro_ws/wiki/1.-Components#12-bindings)
  - [1.3 Render flows](https://github.com/andrei-antal/db_ng_intro_ws/wiki/1.-Components#13-render-flows)
  - [1.4 Architecture and communication](https://github.com/andrei-antal/db_ng_intro_ws/wiki/1.-Components#14-component-architecture-and-communication)
- [2. Services, Observables and RxJS](https://github.com/andrei-antal/db_ng_intro_ws/wiki/2.-Services-and-RxJS)
- [3. HTTP](https://github.com/andrei-antal/db_ng_intro_ws/wiki/3.-HTTP)
- [4. Routing](https://github.com/andrei-antal/db_ng_intro_ws/wiki/4.-Routing)
- [5. Forms](https://github.com/andrei-antal/db_ng_intro_ws/wiki/5.-Forms)
