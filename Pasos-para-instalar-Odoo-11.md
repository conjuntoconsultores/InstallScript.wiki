Pasos para instalar Odoo 11

Actualizar
sudo apt update && sudo apt upgrade

Bajar scriptt
sudo wget https://raw.githubusercontent.com/conjuntoconsultores/InstallScript/11.0/odoo_install.sh

sudo chmod +x odoo_install.sh

sudo ./odoo_install.sh

instalar web dependencies
sudo curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g less less-plugin-clean-css

*en revision
_descargamos modulos adicionales_
_git clone https://github.com/OCA/reporting-engine.git –branch=11.0_
_cd reporting-engine/_
_cp -r report_xlsx/ /opt/odoo/addons/_
_cd_
_git clone https://github.com/KonosCL/addons-konos –branch=11.0_
_cd addons-konos/_
_cp -r l10n_cl_chart_of_account/ /opt/odoo/addons/_

_cd /opt/odoo/addons/_

_copiar los modulos de factura electronica_
_git clone https://github.com/dansanti/user_signature_key –branch=11.0 &&_
_git clone https://github.com/dansanti/l10n_cl_fe –branch=11.0 &&_
_git clone https://github.com/dansanti/l10n_cl_dte_point_of_sale –branch=11.0_
