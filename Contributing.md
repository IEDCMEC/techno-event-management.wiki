# Contributing Guide

We're really excited that you're interested in contributing to Techno Event Management System! Before submitting your contribution, please read through the following guide.

## Prerequisites
We expect contributors to have an understanding of how web apps work, REST APIs, TypeScript, NextJS, ExpressJS and SQL. We also expect you to know how to use Git and GitHub.

## Before you start
Make sure you have downloaded and installed the latest version of NodeJS and NPM. Click [here](https://nodejs.org/en/download) to download. Also, make sure that you download [PNPM](https://pnpm.io) as this project uses it. Click [here](https://pnpm.io/installation) to download [PNPM](https://pnpm.io).

## Repo Setup

To develop locally, fork the Techno Event Management repository and clone it in your local machine. This repo is a mono repo managed using Turborepo. The package manager used to install and link dependencies must be [PNPM](https://pnpm.io).

1. Copy the `.env.example` file in `web-client` to `.env.local`
1. Copy the `.env.example` file in `core` to `.env`
1. Run `pnpm i` in the root folder.
1. Run `pnpm run dev` in the root folder.

The web client will be running in http://localhost:3000 and the serve in http://localhost:3001