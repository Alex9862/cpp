# Руководство по развёртыванию и запуску (Deployment)

Инструкция проверена на чистой системе **Ubuntu 22.04 / 24.04 (x86_64)** с работой полностью в офлайн-режиме после скачивания модели и зависимостей.

## 1. Установка системных зависимостей
```bash
sudo apt update
sudo apt install -y build-essential cmake git libcurl4-openssl-dev wget curl time
```

## 2. Сборка локального сервера `llama-server` и загрузка модели
```bash
mkdir -p ~/ai_tools && cd ~/ai_tools
REPO_URL="https://github.com""/ggml-org/llama.cpp.git"
git clone "\$REPO_URL"
cd llama.cpp
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DLLAMA_OPENSSL=OFF
cmake --build build --config Release --target llama-server -j \$(nproc)

mkdir -p models
HF_URL="https://huggingface.co""/Qwen/Qwen2.5-1.5B-Instruct-GGUF/resolve/main/qwen2.5-1.5b-instruct-q4_k_m.gguf"
curl -4 -L -C - -o models/qwen2.5-1.5b-instruct-q4_k_m.gguf "\$HF_URL"
```

## 3. Запуск `llama-server`
В отдельном терминале запустите сервер:
```bash
cd ~/ai_tools/llama.cpp
./build/bin/llama-server \
  -m models/qwen2.5-1.5b-instruct-q4_k_m.gguf \
  --alias local-model \
  -c 2048 -ngl 0 -t 4 -np 1 \
  --host 127.0.0.1 --port 8080
```
Проверка готовности:
```bash
curl http://127.0.0.1:8080/health
# Ожидаемый ответ: {"status":"ok"}
```

## 4. Сборка и запуск `student_kitchen`
Перейдите в каталог проекта `assignments/lesson08/Konovalov`:
```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j \$(nproc)
ctest --test-dir build --output-on-failure

./build/student_kitchen --help
./build/student_kitchen --query "У меня 250 рублей, хочу быстрый ужин без лука, дома есть рис и яйца"
```
