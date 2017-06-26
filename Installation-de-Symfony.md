**Définir les répertoires de caches et logs dans <code>/tmp</code> :**<br>
Il est conseillé de redéfinir les répertoires de cache et log en ajoutant ces méthodes dans le fichier <code>/app/AppKernel.php</code>
<pre>
/**
 * Définition du répertoire de cache
 * @return string [PATH du répertoire de cache]
 */
public function getCacheDir(): string {
    return '/tmp/#NOM_PROJET#/cache/'.$this->getEnvironment();
}
</pre><br>
<pre>
/**
 * Définition du répertoire de logs
 * @return string [PATH du répertoire de logs]
 */
public function getLogDir(): string {
    return '/tmp/#NOM_PROJET#/logs';
}
</pre><br><br>
**Pour vider la cache, lancer ces commandes dans le conteneur PHP :**<br>
<code>echo "php /var/www/html/bin/console cache:clear" > /tmp/cacheClear.sh</code><br>
<code>echo "chown -R www-data:www-data /tmp/<NOM_PROJET>/cache/" >> /tmp/cacheClear.sh</code><br>
<code>chmod +x /tmp/cacheClear.sh</code><br>
<code>mv /tmp/cacheClear.sh /usr/local/bin/cacheClear</code><br>
Il suffit désormais de lancer la commande <code>cacheClear</code> afin de vider la cache et rajouter les droits nécessaires aux fichiers de cache