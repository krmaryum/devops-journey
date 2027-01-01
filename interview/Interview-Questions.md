# DevOps Interview Questions

Questions from my live classes and daily practice, with answers in my own words.

Each entry has a short answer to say first, then an example from my own work, and the source.

## Linux & Shell Scripting

## Networking

## Git & GitHub

### Q1. What does the error "src refspec main does not match any" mean?

**Short answer:** Git cannot find a local branch called `main` to push. This usually means nothing has been committed yet, or the branch has a different name.

**How to fix it:** Run `git status` and `git branch` to check. If there is no commit, run `git add .` and `git commit`, then push. If the branch has another name, push that name or rename it with `git branch -M main`.

**My example:** I got this error when setting up this repository, because I ran `git push` before `git commit`.

**Source:** My own practice, 31 December 2026

## Docker

## AWS

## CI/CD & DevSecOps

## Terraform

## Kubernetes & GitOps

## Ansible

## Monitoring & Observability

## Agentic AI

## Scenario-based questions

## HR round

