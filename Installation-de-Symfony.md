**Définir les répertoires de caches et logs dans <code>/tmp</code> :**<br>
<code>
public function getCacheDir() {
    return '/tmp/<NOM_PROJET>/cache/'.$this->getEnvironment();
}
</code><br>
<code>
public function getLogDir() {
    return '/tmp/<NOM_PROJET>/logs';
}
</code><br><br>
**Pour vider la cache, lancer ces commandes dans le conteneur PHP :**<br>
<code>echo "php /var/www/html/bin/console cache:clear" > /tmp/cacheClear.sh</code><br>
<code>echo "chown -R www-data:www-data /tmp/<NOM_PROJET>/cache/" >> /var/www/cacheClear.sh</code><br>
<code>chmod +x /tmp/cacheClear.sh</code><br>
<code>mv /tmp/cacheClear.sh /usr/local/bin/clearCache</code><br>
Il suffit désormais de lancer la commande <code>clearCache</code> afin de vider la cache et rajouter les droits nécessaires aux fichiers de cache