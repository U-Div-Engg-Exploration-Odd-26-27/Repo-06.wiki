// Only the 7 subfunctions from the Team 06 morphological chart (ED2-CD sheet) + functioning, cost, source.
// "image" = file inside /images (download from the product page and save with that name).
// Use null for anything the source does not state, so nothing is guessed.
const MACHINES = [
  {
    name: "Roborock S8 Pro Ultra",
    image: "images/roborock-s8-pro-ultra.jpg",
    navigation: "PreciSense LiDAR (LDS) laser sensor with 2D/3D mapping",
    locomotion: null,
    cleaning: "Dual rubber roller brush (DuoRoller) plus VibraRise 2.0 vibrating mop, about 3,000 vibrations/min; dock empties, washes and dries",
    suction: "6,000 Pa suction motor",
    power: "5,200 mAh Li-ion battery; up to 180 min on quiet mode",
    obstacle: "Reactive 3D structured-light obstacle recognition",
    control: null,
    functioning: "Maps the home with LiDAR, vacuums and mops in one pass, lifts the mop over carpet, then returns to the dock to empty, wash, refill and dry.",
    cost: "US$1,599.99 (list); about EUR 1,131 at one EU retailer",
    source: [
      ["smartrobotreviews.com (price, battery)", "https://smartrobotreviews.com/s/robot-vacuums/roborock-s8-pro-ultra-vs-s8-vs-s8/"],
      ["en.renewed.se (navigation, features)", "https://en.renewed.se/pages/roborock-s8-pro-ultra-specifikation"],
      ["shop.mdpcloud.com (EUR price)", "https://shop.mdpcloud.com/smart-devices/vacuum-cleaners-robots/vacuum-cleaner-robot-s8p-ultra-white-s8pu02-00-roborock-1391784"]
    ]
  },
  {
    name: "iRobot Roomba Combo j7+",
    image: "images/roomba-combo-j7-plus.jpg",
    navigation: "PrecisionVision front camera (vSLAM) with smart mapping",
    locomotion: null,
    cleaning: "Rubber brush rollers, one side brush, fully retractable mop pad, 0.21 L water tank",
    suction: "Suction power not stated in source",
    power: "Lithium-ion battery; 2,210 mAh listed by one source; runtime quoted as 75 to 120 min depending on source",
    obstacle: "Camera-based object recognition and cliff (anti-drop) sensor",
    control: null,
    functioning: "Maps with a camera, vacuums and mops, lifts the mop pad on carpet, and empties itself into a bagged dock.",
    cost: "US$999.99 regular price",
    source: [
      ["bestreviews.com (price, runtime)", "https://bestreviews.com/home/vacuums/irobot-roomba-combo-j7"],
      ["smartrobotreviews.com (specs)", "https://smartrobotreviews.com/g/rv/irobot-roomba-combo-j7"],
      ["galaxus.fr (listing)", "https://galaxus.fr/en/s2/product/irobot-roomba-combo-j7-vacuum-mopping-robot-robot-vacuum-cleaners-22503264"]
    ]
  },
  {
    name: "Dreame L10s Ultra",
    image: "images/dreame-l10s-ultra.jpg",
    navigation: "LDS laser (LiDAR) navigation with RGB camera assistance",
    locomotion: null,
    cleaning: "One side brush, vibrating mop pad with automatic lift and auto mop washing in dock",
    suction: "5,300 Pa",
    power: "5,200 mAh battery; 210 min runtime, about 260 min charge time",
    obstacle: "AI camera obstacle recognition and cliff sensor",
    control: null,
    functioning: "Maps with LiDAR, vacuums and mops, then returns to the dock to empty the bin, wash the mop and refill the water tank.",
    cost: "US$1,299 to 1,299.99",
    source: [
      ["smartrobotreviews.com (specs)", "https://smartrobotreviews.com/g/rv/dreame-l10s-ultra/"],
      ["nextpit.com (price, review)", "https://nextpit.com/dreame-l10s-ultra-review"],
      ["techadvisor.com (review)", "https://www.techadvisor.com/article/1979031/dreame-l10s-ultra-robot-vacuum-review.html"]
    ]
  }
  // Add 7 more objects here in the same shape to reach 10.
];