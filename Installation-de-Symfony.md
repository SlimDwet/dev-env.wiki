Définir les répertoires de caches et logs dans <code>/tmp</code> (dans l'attente d'une meilleure solution)<br>
<code>
public function getCacheDir() {
    return '/tmp/symfony/cache/'.$this->getEnvironment();
}
</code><br>
<code>
public function getLogDir() {
    return '/tmp/symfony/logs';
}
</code>

