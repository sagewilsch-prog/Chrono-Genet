# Chrono-Genet
A game breeding any animals from both Feline and Dog branches.And it is Online and Offline and the in game currency is Chrono Gems,first day log in is 40K and daily is 10K and their is events and  exotic,create how the hybrid can turn out like fur coat colour and appearance and traits, conquer nations
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Endless Breeding Sandbox</title>
<style>
  body { font-family: sans-serif; background:#222; color:#eee; margin:0; padding:0;}
  #main { padding:10px; }
  button { margin:5px; padding:10px; border:none; border-radius:5px; background:#444; color:#fff;}
  button:hover { background:#666; cursor:pointer;}
  .section { border:1px solid #555; padding:10px; margin:10px 0; border-radius:8px; background:#333;}
  input { padding:5px; border-radius:5px; border:none;}
</style>
</head>
<body>
<div id="main">
  <h1>Endless Breeding Sandbox</h1>

  <!-- Chrono Gems -->
  <div id="status" class="section">
    <b>Chrono Gems:</b> <span id="gemCount">0</span>
  </div>

  <!-- Events -->
  <div id="events" class="section">
    <b>Active Events:</b>
    <div id="eventBox"></div>
  </div>

  <!-- Breeding -->
  <div id="breeding" class="section">
    <h3>Breed Animals</h3>
    <button onclick="breedUI()">Breed Selected Animals</button>
    <div id="animalList"></div>
  </div>

  <!-- Exploration -->
  <div id="exploration" class="section">
    <h3>Explore</h3>
    <button onclick="exploreZone('Forest')">Explore Forest</button>
    <button onclick="exploreZone('Jungle')">Explore Jungle</button>
    <button onclick="exploreZone('Frozen Jungle')">Explore Frozen Jungle</button>
  </div>

  <!-- Nations -->
  <div id="nation" class="section">
    <h3>Create Nation</h3>
    <input type="text" id="nationName" placeholder="Nation Name">
    <button onclick="createNationUI()">Create Nation</button>
    <div id="nationList"></div>
  </div>

  <!-- Shop -->
  <div id="shop" class="section"></div>
</div>

<script>
// -------------------- GLOBAL VARIABLES --------------------
let animals = [];
let nations = [];
let populationCounters = {};
let speciesBonuses = {
  "Lion": {breedingRate:1.05, gemBonus:0, explorationBonus:0},
  "Black Panther": {breedingRate:1.02, gemBonus:0, explorationBonus:0.05},
  "Panthera": {breedingRate:1.10, gemBonus:0.05, explorationBonus:0.10},
  "Cheetah": {breedingRate:1.03, gemBonus:0, explorationBonus:0.05},
  "Mythic Feline": {breedingRate:1.20, gemBonus:0.1, explorationBonus:0.15},
  "Legendary Canine": {breedingRate:1.15, gemBonus:0.1, explorationBonus:0.1}
};
let events = [];
let updates = [];
let activeBonuses = {breedingRate:1, gemBonus:0, explorationBonus:0, rareAnimalBonus:0, packBonus:0};
let gemCount = 0;

// -------------------- LOCAL STORAGE LOAD --------------------
function loadData(){
  animals = JSON.parse(localStorage.getItem("animals")||"[]");
  nations = JSON.parse(localStorage.getItem("nations")||"[]");
  gemCount = parseInt(localStorage.getItem("gems")||"0");
  displayGems();
  loadShop();
  applyUpdates();
  initEvents();
  applyEventBonuses();
  applyBonuses();
  showActiveEventsUI();
  updateAnimalList();
  updateNationList();
}
function saveData(){
  localStorage.setItem("animals", JSON.stringify(animals));
  localStorage.setItem("nations", JSON.stringify(nations));
  localStorage.setItem("gems", gemCount);
  saveShop();
}

// -------------------- GEM FUNCTIONS --------------------
function addGems(amount){
  gemCount += Math.floor(amount);
  displayGems();
  saveData();
}
function spendGems(amount){
  if(gemCount>=amount){
    gemCount -= amount;
    displayGems();
    saveData();
    return true;
  } else {
    alert("Not enough Chrono Gems!");
    return false;
  }
}
function displayGems(){
  document.getElementById("gemCount").innerText = gemCount;
}

// -------------------- BREEDING --------------------
function breedUI(){
  if(animals.length<2){ alert("Need at least 2 animals to breed!"); return;}
  let parent1 = animals[0]; 
  let parent2 = animals[1];
  breedEndless(parent1,parent2);
}
function breedEndless(p1,p2){
  let offspring = {};
  // Determine species
  if((p1.species==="Lion" && p2.species==="Black Panther")||(p1.species==="Black Panther" && p2.species==="Lion")){
    offspring.species = "Panthera";
  } else { offspring.species = Math.random()<0.5?p1.species:p2.species; }

  // Traits (player input optional)
  offspring.coatColor = prompt("Coat color (blank=random)") || (Math.random()<0.5?p1.coatColor||"Golden":p2.coatColor||"Black");
  offspring.pattern = prompt("Pattern (blank=random)") || "Random";
  offspring.eyes = prompt("Eyes (blank=random)") || "Green";
  offspring.size = prompt("Size (blank=random)") || "Medium";
  offspring.fur = prompt("Fur (blank=random)") || "Short";

  // Rare chance
  let totalRare = 0.23 + activeBonuses.rareAnimalBonus;
  offspring.trait = Math.random()<totalRare?"Elemental/Exotic":"Normal";
  offspring.branch = p1.branch || "Feline";
  offspring.population = 1;

  addAnimal(offspring);
  applyBonuses();
  updateAnimalList();
  alert(`🐾 New offspring: ${offspring.species}`);
}
function addAnimal(a){ animals.push(a);
  if(!populationCounters[a.species]) populationCounters[a.species]=0;
  populationCounters[a.species]+=1; saveData();}

// -------------------- PASSIVE BONUSES --------------------
function applyBonuses(){
  activeBonuses.breedingRate=1; activeBonuses.gemBonus=0; activeBonuses.explorationBonus=0; activeBonuses.rareAnimalBonus=0; activeBonuses.packBonus=0;
  animals.forEach(a=>{
    let b = speciesBonuses[a.species];
    if(b){ activeBonuses.breedingRate*=b.breedingRate; activeBonuses.gemBonus+=b.gemBonus; activeBonuses.explorationBonus+=b.explorationBonus; }
  });
}

// -------------------- ANIMAL LIST --------------------
function updateAnimalList(){
  let html="";
  animals.forEach((a,i)=>{html+=`${i+1}. ${a.species} (${a.trait})<br>`;});
  document.getElementById("animalList").innerHTML = html;
}

// -------------------- EXPLORATION --------------------
function exploreZone(zone){
  let rewardChance=Math.random();
  if(rewardChance<0.2){
    addGems(5000*(1+activeBonuses.explorationBonus));
    alert(`Exploration success! Found ${Math.floor(5000*(1+activeBonuses.explorationBonus))} Chrono Gems in ${zone}`);
  } else if(rewardChance<0.3){
    let newAnimal={species:"Elemental Feline",branch:"Feline",trait:"Ice",population:1,coatColor:"White",pattern:"Spotted",eyes:"Blue",size:"Medium",fur:"Short"};
    addAnimal(newAnimal);
    alert(`Exploration success! Found a rare Elemental Feline in ${zone}!`);
  } else { alert(`Exploration in ${zone} yielded nothing.`);}
}

// -------------------- NATION BUILDING --------------------
function createNationUI(){
  let name=document.getElementById("nationName").value;
  if(!name){ alert("Enter a name!"); return;}
  createNation(name);
  updateNationList();
  document.getElementById("nationName").value="";
}
function createNation(name){
  nations.push({name:name,population:0,specialBonuses:{breedingRate:1.1,gemBonus:5000}});
  saveData();
}
function updateNationList(){
  let html="";
  nations.forEach((n,i)=>{html+=`${i+1}. ${n.name}<br>`;});
  document.getElementById("nationList").innerHTML = html;
}

// -------------------- EVENTS --------------------
function initEvents(){
  events=[
    {id:"monthly_festival",name:"Lunar Breeding Festival",type:"monthly",startDay:1,durationDays:7,description:"Double breeding success & higher chance for elementals!",rewards:{breedingRate:2,gemBonus:10000,rareAnimalBonus:0.15}},
    {id:"midweek_mystery",name:"Mystery Pack Day",type:"weekly",durationDays:2,description:"Special packs available & rare animal chance increased!",rewards:{packBonus:1,rareAnimalBonus:0.10}},
    {id:"frozen_jungle",name:"Frozen Jungle Discovery",type:"timed",durationDays:3,description:"Find ice-elemental animals!",rewards:{explorationBonus:0.2,gemBonus:5000}},
    {id:"panthera_awake",name:"Panthera Awakening",type:"special",durationDays:5,description:"Panthera breeding success greatly increased!",rewards:{breedingRate:1.5,rareAnimalBonus:0.30}}
  ];
}
function getActiveEvents(){
  const today=new Date().getDate();
  let active=[];
  events.forEach(ev=>{
    if(ev.type==="monthly" && today>=ev.startDay && today<ev.startDay+ev.durationDays){active.push(ev);}
    if(ev.type==="weekly" && Math.random()<0.05){active.push(ev);}
    if(ev.type==="timed"){
      let last=localStorage.getItem(ev.id+"_last");
      if(!last || Date.now()-parseInt(last)>1000*60*60*24*7){active.push(ev); localStorage.setItem(ev.id+"_last",Date.now());}
    }
  });
  return active;
}
function applyEventBonuses(){
  let active=getActiveEvents();
  activeBonuses.breedingRate=1; activeBonuses.gemBonus=0; activeBonuses.explorationBonus=0; activeBonuses.rareAnimalBonus=0; activeBonuses.packBonus=0;
  active.forEach(ev=>{
    if(ev.rewards.breedingRate) activeBonuses.breedingRate*=ev.rewards.breedingRate;
    if(ev.rewards.gemBonus) activeBonuses.gemBonus+=ev.rewards.gemBonus;
    if(ev.rewards.explorationBonus) activeBonuses.explorationBonus+=ev.rewards.explorationBonus;
    if(ev.rewards.rareAnimalBonus) activeBonuses.rareAnimalBonus+=ev.rewards.rareAnimalBonus;
    if(ev.rewards.packBonus) activeBonuses.packBonus+=ev.rewards.packBonus;
  });
}
function showActiveEventsUI(){
  let div=document.getElementById("eventBox"); div.innerHTML="";
  let active=getActiveEvents();
  if(active.length===0){ div.innerHTML="No active events currently.";}
  else{ active.forEach(ev=>{ div.innerHTML+=`<b>${ev.name}:</b> ${ev.description}<br>`;});}
}

// -------------------- SHOP --------------------
let shopItems=[];
function loadShop(){
  shopItems = JSON.parse(localStorage.getItem("shopItems")||"[]");
  if(shopItems.length===0){
    shopItems=[
      {id:"gems_7000",name:"7,000 Chrono Gems",type:"currency",priceMoney:230,priceGems:0,purchased:false},
      {id:"legendary_feline",name:"Legendary Animal",type:"animal",priceMoney:0,priceGems:7000,purchased:false}
    ];
  }
  showShop();
}
function saveShop(){localStorage.setItem("shopItems",JSON.stringify(shopItems));}
function showShop(){
  let div=document.getElementById("shop"); div.innerHTML="<h3>Shop</h3>";
  shopItems.forEach(item=>{
    let btnText=item.type==="currency"?`Buy ${item.name} (${item.priceMoney} Rand)`:`Buy ${item.name} (${item.priceGems} Gems)`;
    let status=item.purchased?" ✅ Purchased":"";
    div.innerHTML+=`<button onclick="purchaseItem('${item.id}')">${btnText}</button>${status}<br>`;
  });
}
function purchaseItem(id){
  let item=shopItems.find(i=>i.id===id); if(!item) return;
  if(item.type==="currency"){ if(confirm(`Buy ${item.name} for ${item.priceMoney} Rand?`)){ addGems(7000); item.purchased=true; saveShop(); showShop(); alert("Purchase successful!");}}
  else if(item.type==="animal"){ if(spendGems(item.priceGems)){ addAnimal({species:"Legendary Feline",branch:"Feline",trait:"Legendary",coatColor:"Mystic Gold",pattern:"Mystic",eyes:"Emerald",size:"Large",fur:"Long",population:1}); item.purchased=true; saveShop(); showShop(); updateAnimalList(); alert("Legendary Animal added!");}}
}

// -------------------- UPDATES --------------------
function applyUpdates(){
  updates=[
    {id:"update_101",addedSpecies:[{species:"Panthera",branch:"Feline",trait:"Crossbreed",coatColor:"Dark",pattern:"Mixed",eyes:"Green"}],addedEvents:[{id:"frozen_jungle",name:"Frozen Jungle Discovery",type:"timed",durationDays:3,description:"Find ice-elemental animals!",rewards:{explorationBonus:0.2,gemBonus:5000}}]},
    {id:"update_102",addedSpecies:[{species:"Legendary Canine",branch:"Dog",trait:"Legendary",coatColor:"Gold",pattern:"Mystic",eyes:"Red"}],addedBonuses:[{species:"Panthera",breedingRate:1.15,gemBonus:5000,explorationBonus:0.10}]}
  ];
  let applied=JSON.parse(localStorage.getItem("appliedUpdates")||"[]");
  updates.forEach(upd=>{
    if(!applied.includes(upd.id)){
      if(upd.addedSpecies){ upd.addedSpecies.forEach(s=>{ if(!animals.find(a=>a.species===s.species)) addAnimal({...s,population:0});});}
      if(upd.addedEvents){ upd.addedEvents.forEach(e=>{ if(!events.find(ev=>ev.id===e.id)) events.push(e);});}
      if(upd.addedBonuses){ upd.addedBonuses.forEach(b=>{speciesBonuses[b.species]={...speciesBonuses[b.species],...b};});}
      applied.push(upd.id);
    }
  });
  localStorage.setItem("appliedUpdates",JSON.stringify(applied));
}

// -------------------- INITIALIZATION --------------------
loadData();

</script>
</body>
</html>
