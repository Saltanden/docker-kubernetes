\# Lesson 05 - Kubernetes: Pod, Deployment, ReplicaSet



\## Завдання 1: Deployment з 10 репліками



kubectl apply -f configmap.yaml

kubectl apply -f deployment.yaml

kubectl get pods



\# Результат: 10 подів в статусі Running



\## Завдання 2: Зміна ConfigMap



\# Змінив APP\_MESSAGE з "v1" на "v2"

kubectl apply -f configmap.yaml

kubectl rollout restart deployment/course-app



\# Перевірка:

kubectl exec deployment/course-app -- env | findstr APP\_MESSAGE

\# APP\_MESSAGE=Hello from ConfigMap v2



\## Завдання 3: Оновлення образу



kubectl set image deployment/course-app course-app=nginx:1.26

kubectl rollout status deployment/course-app

kubectl rollout history deployment/course-app



\# Kubernetes поступово замінив всі поди на нову версію



\## Завдання 4: RollingUpdate з різними значеннями



\# maxUnavailable: 2 - одночасно недоступні максимум 2 поди

\# maxSurge: 2 - одночасно створюється максимум 2 додаткових поди

\# Під час оновлення працювали одночасно 2 версії образу



kubectl set image deployment/course-app course-app=nginx:1.27

kubectl get pods -w



\## Завдання 5: Recreate стратегія



kubectl apply -f deployment-recreate.yaml

kubectl get pods -w



\# Всі 10 подів запустились ОДНОЧАСНО (не поступово)



\## Порівняння стратегій



\### RollingUpdate

Переваги: zero-downtime, поступове оновлення, можна відкотити

Недоліки: одночасно працюють 2 версії, потрібно більше ресурсів



\### Recreate

Переваги: чисте оновлення — тільки одна версія, простіше

Недоліки: є downtime під час оновлення

