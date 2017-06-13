Définir les répertoires de caches et logs dans <code>/tmp</code> (dans l'attente d'une meilleure solution)<br>
<code>
public function getCacheDir() {
    return '/tmp/<NOM_PROJET>/cache/'.$this->getEnvironment();
}
</code><br>
<code>
public function getLogDir() {
    return '/tmp/<NOM_PROJET>/logs';
}
</code>

