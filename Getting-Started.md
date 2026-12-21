# Начало работы

1. Проверьте [[Developer-Environment]].
2. В корне репозитория кода выполните команды ниже.
3. Откройте http://127.0.0.1:8000 и выберите «IP и вход».
4. Проверьте результат. HTTP добавляет 20, IP-адрес 30, слово login ещё 15. Всего 65 баллов.
5. Остановите процесс сочетанием Ctrl+C.

```powershell
py -3 test_ci.py
py -3 build.py
py -3 dist/phishguard.pyz --smoke-test
py -3 dist/phishguard.pyz
```

<details>
<summary>Если порт уже используется</summary>

Выполните `py -3 dist/phishguard.pyz --port 8001` и откройте http://127.0.0.1:8001.

</details>

[[Home]] · [[Testing-and-CICD]]
