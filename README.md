# Домашнее задание к занятию "`Хранение в K8s`" - `Белов Михаил`

### Примерное время выполнения задания — 180 минут

### Цель задания

Научиться работать с хранилищами в тестовой среде Kubernetes:
- обеспечить обмен файлами между контейнерами пода;
- создавать **PersistentVolume** (PV) и использовать его в подах через **PersistentVolumeClaim** (PVC);
- объявлять свой **StorageClass** (SC) и монтировать его в под через PVC.

Это задание поможет вам освоить базовые принципы взаимодействия с хранилищами в Kubernetes — одного из ключевых навыков для работы с кластерами. На практике Volume, PV, PVC используются для хранения данных независимо от пода, обмена данными между подами и контейнерами внутри пода. Понимание этих механизмов поможет вам упростить проектирование слоя данных для приложений, разворачиваемых в кластере k8s.

---

## Подготовка


### Чеклист готовности

1. Установленное k8s-решение (например, MicroK8S).

![Microk8s version](./img/mk8s_vers.png)

2. Установленный локальный kubectl.

![Kubectl version](./img/kctl_vrs.png)

3. Редактор YAML-файлов с подключенным Git-репозиторием.

![VSC version](./img/vsc_vrs.png)

---

### Инструменты, которые пригодятся для выполнения задания

1. [Описание Volumes](https://kubernetes.io/docs/concepts/storage/volumes/).
2. [Описание Ephemeral Volumes](https://kubernetes.io/docs/concepts/storage/volumes/).
3. [Описание PersistentVolume](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).
4. [Описание PersistentVolumeClaim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).
5. [Описание StorageClass](https://kubernetes.io/docs/concepts/storage/storage-classes/).
6. [Описание Multitool](https://github.com/wbitt/Network-MultiTool).

---

## Задание 1. Volume: обмен данными между контейнерами в поде

### Задача

Создать Deployment приложения, состоящего из двух контейнеров, обменивающихся данными.

### Шаги выполнения

1. Создать [Deployment приложения](./deployment.yml), состоящего из контейнеров busybox и multitool.
2. Настроить busybox на запись данных каждые 5 секунд в [некий файл](Hello.txt) в общей директории.
3. Обеспечить возможность чтения файла контейнером multitool.
```
alias k=kubectl
```

![Input dir in Multitool container](./img/input_dir.png)

---

## Задание 2. PV, PVC

### Задача

Создать Deployment приложения, использующего локальный PV, созданный вручную.

### Шаги выполнения

1. Создать [Deployment приложения](deployment_pv.yml), состоящего из контейнеров busybox и multitool, использующего созданный ранее PVC
2. Создать [PV](pv.yml) и [PVC](pvc.yml) для подключения папки на локальной ноде, которая будет использована в поде.
- Запуск PV, PVC и проверка статуса:
```
k apply -f pv.yml
k apply -f pvc.yml
k get pv
k get pvc
```
![PV, PVC status](./img/pv_pvc_sts.png)

3. Продемонстрировать, что контейнер multitool может читать данные из файла в смонтированной директории, в который busybox записывает данные каждые 5 секунд.
```
k apply -f deployment_pv.yml
k exec -it busybox-multitool-779f45cf7d-6drld  -c multitool -- bash
```
![Input dir at PV](./img/pv_input_dir.png)
4. Удалить Deployment и PVC. Продемонстрировать, что после этого произошло с PV. Пояснить, почему. (Используйте команду `kubectl describe pv`).
5. Продемонстрировать, что файл сохранился на локальном диске ноды. Удалить PV. Продемонстрировать, что произошло с файлом после удаления PV. Пояснить, почему.

![PV, PVC, Deploy delete](./img/pv_pvc_deploy_delete.png)

`После удаления PV, PVC и deplloy файл сохраняется на локальной ноде т.к. по умолчанию выбрана политика retain (сохранения содержимого):`
![File retain](./img/file_retain.png)

---

## Задание 3. StorageClass

### Задача

Создать Deployment приложения, использующего PVC, созданный на основе StorageClass.

### Шаги выполнения

1. Создать Deployment приложения, состоящего из контейнеров busybox и multitool, использующего созданный ранее PVC.
2. Создать SC и PVC для подключения папки на локальной ноде, которая будет использована в поде.
3. Продемонстрировать, что контейнер multitool может читать данные из файла в смонтированной директории, в который busybox записывает данные каждые 5 секунд.
```
k apply -f sc.yml 
k apply -f pv_sc.yml 
k apply -f pvc_sc.yml
k apply -f deployment_sc.yml
k get sc
k get pv
k get pvc
k get pods
k exec -it busybox-multitool-779f45cf7d-zqff8 -c multitool -- bash
```

![SC share](./img/sc_shr.png)