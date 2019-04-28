**Note: this tutorial relies on a unimplemented method. Do not use!**

To get pairings of a specific round you can use the `Round::getPairings()` method.

First, import your sws-file using the `Sws::readSws()` method. Using the `Tournament::getRoundByNo()` method you can get a specific round. `Tournament::getRoundByNo()` takes 1 integer parameter that defines the round no. The very first round has number 0.

** TODO: change first round no to 1 **

When you have the round object you can the `Round::GetPairings()' method to get the pairings for the round. This method returns an Array of `Pairing` objects making it easy to iterate over itusing foreach.

## Example
````php
require_once('vendor/autoload.php'');
use JeroenED/Libpairtwo/Sws;

$sws = Sws::readSws('mycompetition.sws);
$tournament = $sws->getTournament();
$pairings = $tournament->getRoundByNo($_GET['round'])->getPairings();
foreach($pairings as $pairing) {
    $player = $pairing->getPlayer()->getName();
    $opponent = $pairing->getOpponent()->getName();
    $color = $pairing->getColor()- >getColor()->getKey();
    echo $player . ' against ' . $opponent . ' using ' . $color;
}