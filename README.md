# Drone Interceptor Sim — запуск у Docker (Windows + WSL2)

Gazebo 11 + ArduPilot SITL + ROS 2 Humble + MAVROS + YOLOv8 у Dev Container.
Контейнер побудований на `osrf/ros:humble-desktop` (Ubuntu 22.04), тож версія Ubuntu у WSL може бути новішою.

## 1. WSL (PowerShell від адміністратора)
```powershell
wsl --list --verbose          # перевірка: чи вже є WSL і які дистрибутиви
wsl --install -d Ubuntu-24.04 # лише якщо Ubuntu ще немає
wsl --update
```
Перезавантажте ПК, якщо попросить, і створіть користувача Ubuntu.
Бажано дати WSL більше пам'яті: див. `docs/WINDOWS_WSL2.md`, крок 2 (`.wslconfig`).

## 2. Docker Engine всередині Ubuntu (WSL)
Конфіг розрахований на Docker **всередині WSL** (потрібні `/dev/dxg`, `/usr/lib/wsl`, `/mnt/wslg`), а не на Docker Desktop.
```bash
docker --version && docker run --rm hello-world   # перевірка: чи вже встановлено і працює
```
Якщо немає:
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER     # щоб docker працював без sudo (потрібно для VS Code)
```
Потім у PowerShell `wsl --shutdown` і знову відкрийте Ubuntu.

## 3. VS Code
Встановіть у Windows VS Code і розширення **WSL** та **Dev Containers**.

## 4. Проєкт
У терміналі Ubuntu (клонувати саме в `~`, **не** в `/mnt/c/...`):
```bash
cd ~
git clone -b feature/add-dev-container https://github.com/Sto81k/drone-interceptor-sim.git
cd drone-interceptor-sim
code .
```
У VS Code: `Ctrl+Shift+P` → **Dev Containers: Reopen in Container**.
Перша збірка образу триває ~40–90 хв (ArduPilot компілюється всередині).

Якщо в системі кілька відеокарт, можна підказати Mesa, яку брати (до `code .`):
`export MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA` (або `AMD`, `Intel`).

## 5. Запуск
У терміналі VS Code (вже всередині контейнера):
```bash
./run_sim.sh      # 7 панелей tmux; команди 1/2/3 вводите в панелі GCS
./stop_sim.sh     # зупинка
```
Gazebo чорний або падає → `export LIBGL_ALWAYS_SOFTWARE=1` і знову `./run_sim.sh`.
