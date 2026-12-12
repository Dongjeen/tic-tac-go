# TicTac-Go

A Tic Tac Toe mobile app built with React Native, Expo and TypeScript. Players sign in with an email, choose X or O, play on one device, and keep win, loss and draw stats per player on the device.

SAIT Software Development team project ("Team TriUnity"), Aug 2025.

> 한국어 요약: React Native(Expo)와 TypeScript로 만든 틱택토 모바일 앱이에요. 이메일로 로그인하고 X나 O를 골라 한 기기에서 둘이 대전하며, 플레이어별 전적을 기기에 저장해요. SAIT 팀 프로젝트입니다.

## Features

- Login screen (email only; used as a local player profile, no server)
- Game screen with turn tracking and winning-line detection
- Result screen and per-player stats (wins, losses, draws), saved with AsyncStorage
- Mark preference (X or O) remembered per player
- About screen and a fixed bottom navigation bar

## Tech

React Native 0.79, Expo SDK 53, TypeScript, React Navigation (native stack), React Context, AsyncStorage.

## Run it

```bash
npm install
npx expo start      # then open in Expo Go, an Android emulator, an iOS simulator, or press w for web
```

## Project layout

```text
App.tsx                      Navigation setup
src/context/AppContext.tsx   Player session, mark preference and stats (AsyncStorage)
src/screens/                 Login, Game, Result, Stats, About
src/components/              Fixed bottom bar
```

## Team and my part

Team members: Mark Madara, Dongjeen Han, Gurman Harika.

My part (Dongjeen Han): set up the Expo/TypeScript project and navigation, built the login, game, stats and about screens and the shared app context for sessions and stats, and worked on the bottom bar.

Teammates worked on the result screen and the bottom navigation bar.

## Notes

This repository is a cleaned copy of the original class repository with a fresh history. Student ID numbers were removed from the About screen.
