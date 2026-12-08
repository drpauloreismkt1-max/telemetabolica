# Telemetabólica, plataforma de teleconsulta

Toda alteração enviada para a branch `main` é publicada automaticamente em telemetabolica.com.br (GitHub Actions → FTP do VPS HostGator).

Segredos necessários (Settings → Secrets and variables → Actions):
- `FTP_SERVER`: endereço FTP do servidor (ex.: ftp.telemetabolica.com.br ou o IP do VPS)
- `FTP_USERNAME`: usuário FTP do cPanel
- `FTP_PASSWORD`: senha desse usuário
- `FTP_DIR` (opcional): pasta do site no servidor, com barra no final. Padrão: `public_html/`
