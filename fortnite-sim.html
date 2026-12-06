<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fortnite Creative Simulator</title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: #1a1a2e;
  color: #e0e0e0;
  min-height: 100vh;
  overflow-x: hidden;
}
.app { max-width: 1200px; margin: 0 auto; padding: 20px; }
h1 { text-align: center; font-size: 2.2em; margin-bottom: 30px; color: #fff; }
h1 span { color: #7b2ff7; }
h2 { margin-bottom: 15px; color: #fff; font-size: 1.5em; }
h3 { margin-bottom: 10px; color: #a78bfa; }

/* Main Menu */
.menu { display: flex; flex-direction: column; gap: 20px; align-items: center; }
.menu-btn {
  width: 400px; padding: 25px 30px; background: #16213e;
  border: 2px solid #7b2ff7; border-radius: 12px;
  color: #fff; font-size: 1.2em; cursor: pointer;
  transition: all 0.3s; text-align: left; position: relative; overflow: hidden;
}
.menu-btn:hover { background: #7b2ff7; transform: scale(1.03); box-shadow: 0 0 30px rgba(123,47,247,0.4); }
.menu-btn .icon { font-size: 1.8em; margin-right: 15px; }
.menu-btn .desc { font-size: 0.75em; color: #999; margin-top: 5px; }
.menu-btn:hover .desc { color: #ddd; }

/* Panels */
.panel { display: none; background: #16213e; border-radius: 16px; padding: 30px; border: 1px solid #2a2a4a; }
.panel.active { display: block; }
.back-btn {
  background: none; border: 1px solid #555; color: #aaa;
  padding: 8px 16px; border-radius: 8px; cursor: pointer; margin-bottom: 20px;
}
.back-btn:hover { border-color: #7b2ff7; color: #fff; }

/* Bracket */
.bracket-container {
  display: flex; align-items: center; justify-content: center;
  gap: 0; padding: 20px 0; overflow-x: auto;
}
.bracket-round { display: flex; flex-direction: column; justify-content: space-around; min-width: 180px; }
.bracket-slot {
  background: #1a1a2e; border: 2px solid #333; border-radius: 10px;
  padding: 12px 16px; margin: 8px 0; display: flex; align-items: center; gap: 10px;
  transition: all 0.3s; min-height: 50px;
}
.bracket-slot:hover { border-color: #7b2ff7; }
.bracket-slot.winner { border-color: #22c55e; background: #1a2e1a; }
.bracket-slot .num {
  background: #333; width: 24px; height: 24px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 0.8em; font-weight: bold; flex-shrink: 0;
}
.bracket-slot .name { font-size: 0.9em; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.bracket-connector {
  display: flex; align-items: center; width: 40px; flex-shrink: 0;
}
.bracket-connector::before {
  content: ''; width: 100%; height: 2px; background: #555;
}
.bracket-final {
  background: #1a1a2e; border: 2px solid #7b2ff7; border-radius: 12px;
  padding: 20px 25px; min-width: 200px; text-align: center;
  box-shadow: 0 0 20px rgba(123,47,247,0.2);
}
.bracket-final .trophy { font-size: 2em; margin-bottom: 10px; }
.bracket-final .label { font-size: 0.8em; color: #888; }
.bracket-final .winner-name { font-size: 1.1em; color: #22c55e; font-weight: bold; margin-top: 5px; }

/* Draft */
.draft-area { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-top: 20px; }
.draft-pool, .draft-roster {
  background: #1a1a2e; border-radius: 12px; padding: 20px;
  border: 1px solid #333; max-height: 500px; overflow-y: auto;
}
.draft-pool h3, .draft-roster h3 { position: sticky; top: -20px; background: #1a1a2e; padding: 10px 0; }
.player-card {
  background: #222244; border: 1px solid #444; border-radius: 8px;
  padding: 12px; margin-bottom: 8px; cursor: pointer; transition: all 0.2s;
  display: flex; justify-content: space-between; align-items: center;
}
.player-card:hover { border-color: #7b2ff7; transform: translateX(3px); }
.player-card.selected { border-color: #22c55e; background: #1a2e1a; }
.player-card .p-name { font-weight: bold; }
.player-card .p-season { font-size: 0.75em; color: #888; }
.player-card .p-stats { font-size: 0.8em; color: #aaa; }
.season-filter {
  margin-bottom: 15px; display: flex; gap: 10px; flex-wrap: wrap;
}
.season-filter select {
  background: #222; color: #fff; border: 1px solid #444;
  padding: 8px 12px; border-radius: 6px; font-size: 0.9em;
}
.size-selector { display: flex; gap: 10px; margin-bottom: 20px; }
.size-btn {
  padding: 10px 20px; background: #222; border: 2px solid #444;
  border-radius: 8px; color: #fff; cursor: pointer; transition: all 0.2s;
}
.size-btn.active { border-color: #7b2ff7; background: #2a1a3e; }
.size-btn:hover { border-color: #7b2ff7; }

/* Career */
.career-progress {
  background: #1a1a2e; border-radius: 12px; padding: 20px; margin-bottom: 20px;
  border: 1px solid #333;
}
.career-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 15px; }
.stat-box {
  background: #222244; border-radius: 8px; padding: 15px; text-align: center;
}
.stat-box .val { font-size: 1.8em; font-weight: bold; color: #7b2ff7; }
.stat-box .lbl { font-size: 0.8em; color: #888; margin-top: 5px; }
.career-actions { display: flex; gap: 15px; margin-top: 20px; flex-wrap: wrap; }
.action-btn {
  padding: 12px 24px; background: #7b2ff7; border: none;
  border-radius: 8px; color: #fff; font-size: 1em; cursor: pointer;
  transition: all 0.2s;
}
.action-btn:hover { background: #9b4ff7; transform: translateY(-2px); }
.action-btn:disabled { background: #444; cursor: not-allowed; transform: none; }
.action-btn.secondary { background: #333; border: 1px solid #555; }
.action-btn.secondary:hover { background: #444; }

/* Team Manager */
.team-players { display: flex; flex-direction: column; gap: 10px; margin-top: 15px; }
.team-player {
  background: #1a1a2e; border-radius: 10px; padding: 15px;
  border: 1px solid #333; display: flex; justify-content: space-between; align-items: center;
}
.team-player .info { display: flex; flex-direction: column; gap: 4px; }
.team-player .name { font-weight: bold; font-size: 1.1em; }
.team-player .role { font-size: 0.8em; color: #888; }
.team-player .stats { display: flex; gap: 15px; font-size: 0.85em; }
.team-player .stats span { color: #aaa; }
.team-player .stats b { color: #22c55e; }
.team-player .remove-btn {
  background: none; border: 1px solid #666; color: #888;
  padding: 5px 10px; border-radius: 5px; cursor: pointer;
}
.team-player .remove-btn:hover { border-color: #ef4444; color: #ef4444; }
.team-name-input {
  background: #1a1a2e; border: 1px solid #444; color: #fff;
  padding: 12px 16px; border-radius: 8px; font-size: 1.1em; width: 100%;
  margin-bottom: 15px;
}
.team-name-input:focus { outline: none; border-color: #7b2ff7; }

/* Game Log */
.game-log {
  background: #111; border-radius: 8px; padding: 15px; margin-top: 20px;
  max-height: 200px; overflow-y: auto; font-size: 0.85em;
  font-family: monospace; line-height: 1.6;
}
.game-log .win { color: #22c55e; }
.game-log .loss { color: #ef4444; }
.game-log .info { color: #60a5fa; }

/* Notification */
.notification {
  position: fixed; top: 20px; right: 20px; background: #22c55e;
  color: #fff; padding: 15px 25px; border-radius: 10px;
  font-weight: bold; z-index: 1000; display: none;
  animation: slideIn 0.3s ease;
}
@keyframes slideIn { from { transform: translateX(100%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }

/* Responsive */
@media (max-width: 768px) {
  .draft-area { grid-template-columns: 1fr; }
  .menu-btn { width: 100%; }
  .bracket-container { flex-direction: column; }   
