# TicTac-Go

A Tic Tac Toe mobile app built with React Native, Expo and TypeScript. Players sign in with an email, choose X or O, play on one device, and keep win, loss and draw stats per player.

SAIT Software Development team project ("Team TriUnity", Aug 2025) with Mark Madara and Gurman Harika.

## What I built

- **Project setup:** the Expo + TypeScript project and screen navigation (React Navigation native stack).
- **Login, game and stats screens:** email sign-in as a local player profile, the game board with turn tracking and winning-line detection, and the per-player stats screen.
- **Shared app state:** `AppContext`, which keeps the current player, their X or O preference, and wins, losses and draws in AsyncStorage.
- **About screen**, and changes to the bottom navigation bar.

Gurman Harika built the result screen and the bottom navigation bar.

## Screenshot

<img src="docs/screenshot-game.png" alt="TicTac-Go game screen: choose X or O for the first turn, 3x3 board, and Reset, Login and About in the bottom bar" width="300">

**Tech:** React Native 0.79, Expo SDK 53, TypeScript, React Navigation, React Context, AsyncStorage. No backend; everything is stored on the device.

> 한국어 요약: React Native(Expo)와 TypeScript로 만든 틱택토 모바일 앱이에요. 제가 프로젝트 구성과 화면 이동, 로그인·게임·전적 화면, 플레이어 정보와 전적을 저장하는 AppContext를 만들었어요. SAIT 팀 프로젝트입니다.

## Run it

```bash
npm install
npx expo start      # open in Expo Go, an Android emulator or an iOS simulator
```

## Project layout

```text
App.tsx                      Navigation setup
src/context/AppContext.tsx   Player session, mark preference and stats (AsyncStorage)
src/screens/                 Login, Game, Result, Stats, About
src/components/              Fixed bottom bar
```

## Notes

This repository is a cleaned copy of the original class repository with a fresh history. Student ID numbers were removed from the About screen.
