# Домашнее задание к занятию "`GIT`" - `Федоров Дмитрий`

### Задание 1

**Что нужно сделать:**

1. Зарегистрируйте аккаунт на GitHub.
2. Создайте новый отдельный публичный репозиторий. Обязательно поставьте галочку в поле «Initialize this repository with a README».
3. Склонируйте репозиторий, используя https протокол git clone ....
4. Перейдите в каталог с клоном репозитория.
5. Произведите первоначальную настройку Git, указав своё настоящее имя и email: git config --global user.name и git config --global user.email johndoe@example.com.

<details>

<summary>Ответ</summary>

![image](img/05.png)

</details>

6. Выполните команду git status и запомните результат.

<details>

<summary>Ответ</summary>

![image](img/06.png)

</details>

7. Отредактируйте файл README.md любым удобным способом, переведя файл в состояние Modified.
8. Ещё раз выполните git status и продолжайте проверять вывод этой команды после каждого следующего шага.

<details>

<summary>Ответ</summary>

![image](img/06.png)

</details>

9. Посмотрите изменения в файле README.md, выполнив команды git diff и git diff --staged.

<details>

<summary>Ответ</summary>

![image](img/09.png)

</details>

10. Переведите файл в состояние staged или, как говорят, добавьте файл в коммит, командой git add README.md.
11. Ещё раз выполните команды git diff и git diff --staged.

<details>

<summary>Ответ</summary>

![image](img/10.png)

</details>

12. Теперь можно сделать коммит git commit -m 'First commit'.

<details>

<summary>Ответ</summary>

![image](img/12.png)

</details>

13. Сделайте git push origin master.

<details>

<summary>Ответ</summary>

![image](img/13.png)


```yaml

```

</details>


В качестве ответа добавьте ссылку на этот коммит в ваш md-файл с решением.



<details>

<summary>Ответ</summary>

[First commit](https://github.com/DemOnMaF/homeworks-GIT/commit/8a90212e4fbe272fab8e5eb6d44cdfbee111b3dc)


</details>


---

### Задание 2

**Что нужно сделать:**

1. Создайте файл .gitignore (обратите внимание на точку в начале файла) и проверьте его статус сразу после создания.

<details>

<summary>Ответ</summary>

![image](img/02.01.png)

</details>

2. Добавьте файл .gitignore в следующий коммит git add....

<details>

<summary>Ответ</summary>

![image](img/02.02.png)

</details>

3. Напишите правила в этом файле, чтобы игнорировать любые файлы .pyc, а также все файлы в директории cache.
4. Сделайте коммит и пуш.

<details>

<summary>Ответ</summary>

![image](img/02.04.png)

</details>


В качестве ответа добавьте ссылку на этот коммит в ваш md-файл с решением.



<details>

<summary>Ответ</summary>

[Second commit](https://github.com/DemOnMaF/homeworks-GIT/commit/e48fba3f629c441352231ba5354d6e98f8255e5a)

</details>


---

### Задание 3

**Что нужно сделать:**

1. Создайте новую ветку dev и переключитесь на неё.
2. Создайте в ветке dev файл test.sh с произвольным содержимым.
3. Сделайте несколько коммитов и пушей в ветку dev, имитируя активную работу над файлом в процессе разработки.
4. Переключитесь на основную ветку.
5. Добавьте файл main.sh в основной ветке с произвольным содержимым, сделайте комит и пуш . Так имитируется продолжение общекомандной разработки в основной ветке во время разработки отдельного функционала в dev ветке.
6. Сделайте мердж dev ветки в основную с помощью git merge dev. Напишите осмысленное сообщение в появившееся окно комита.
7. Сделайте пуш в основной ветке.
8. Не удаляйте ветку dev.

В качестве ответа прикрепите ссылку на граф коммитов github.com...ий/network в ваш md-файл с решением.

<details>

<summary>Ответ</summary>

![image](img/01.png)


```yaml

```

</details>


---

