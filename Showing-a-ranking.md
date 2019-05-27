You can show a ranking by using the `Tournament::getRanking()` method.

First, start by importing your sws-file. Using the resulting Sws-object you can navigate to the tournament and call the `Tournament::getRanking()` method.

The `Tournament::getRanking()` method takes 1 optional boolean parameter. If `true` libpairtwo will provide a ranking using the American System. If `false` or not provided it will use the normal ranking. In any case the shifting points from the sws-file will be applied.

**Todo: Implement shifting points**

`Tournament::getRanking()` returns an array of Player objects. This allows you to iterate through the array using foreach and display the required fields.

## Example

````php
require_once('vendor/autoload.php');

Use JeroenED/Libpairtwo/IOFactory;

$filereader = IOFactory::createReader('Pairtwo-6');
$filereader->read('mycompetition.sws');

$ranking = $filereader->getTournament()->getRanking();
$count = 1;
foreach($ranking as $player) {
    echo $count . ' ' . $player->getName() . '(' . $player.->getPoints() . ')';
    $count++;
}