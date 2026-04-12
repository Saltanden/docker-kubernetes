\# Lesson 01 - Перший контейнер



\## Завдання 1: hello-world

docker run hello-world



\## Завдання 2: nginx на порту 8080

docker run -d -p 8080:80 nginx



\## Результат

Відкрив http://localhost:8080 — Welcome to nginx!


\## Запустити 10 контейнерів з образом `nginx

for ($i=1; $i -le 10; $i++) { docker run -d nginx }

\## Результат

CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS     NAMES
fc448306ca9b   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    mystifying_johnson
adf79a0111bb   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    stupefied_rosalind
09dc8cd0a8a8   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    blissful_haslett
161186ca4e50   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    nostalgic_almeida
fe47d85d866f   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    serene_beaver
4591fa8b05f4   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    xenodochial_bell
f38ab974bc2d   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    distracted_swirles
1fb0f24404a8   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    intelligent_wilson
22f0c0002262   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    awesome_sinoussi
709484204a05   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp    vigorous_moore

\## Зупинка

docker stop $(docker ps -q)

fc448306ca9b
adf79a0111bb
09dc8cd0a8a8
161186ca4e50
fe47d85d866f
4591fa8b05f4
f38ab974bc2d
1fb0f24404a8
22f0c0002262
709484204a05
