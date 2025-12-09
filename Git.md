## Добавление ssh ключей на локальный компьютер

Проверьте наличие существующих ключей<br>
ls -al ~/.ssh/

Если ключей нет - сгенерируйте новые<br>
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

Или для Ed25519:<br>
ssh-keygen -t ed25519 -C "your_email@example.com"

Если у вас уже есть файлы ключей, просто добавьте их в ssh-agent<br>
eval "$(ssh-agent -s)"

Добавьте приватный ключ в ssh-agent:<br>
ssh-add ~/.ssh/id_rsa

Или для Ed25519:<br>
ssh-add ~/.ssh/id_ed25519

Скопируйте публичный ключ для добавления на GitHub/GitLab<br>
cat ~/.ssh/id_rsa.pub<br>
для windows C:/Users/ВАШЕ_ИМЯ_ПОЛЬЗОВАТЕЛЯ/.ssh/

Проверьте подключение<br>
ssh -T git@github.com<br>
Для GitLab:<br>
ssh -T git@gitlab.com

Если у вас несколько ключей, создайте конфиг:<br>
nano ~/.ssh/config<br>
Host github.com<br>
    HostName github.com<br>
    User git<br>
    IdentityFile ~/.ssh/id_rsa_github<br>
    <br>
Host gitlab.com<br>
    HostName gitlab.com<br>
    User git<br>
    IdentityFile ~/.ssh/id_rsa_gitlab<br>

