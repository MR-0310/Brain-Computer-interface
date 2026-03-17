import { useState, useEffect } from "react";
import { motion } from "framer-motion";
import SignalMonitor from "@/components/SignalMonitor";
import NeuralTile from "@/components/NeuralTile";
import NeuralHistory from "@/components/NeuralHistory";
import ConnectionStatus from "@/components/ConnectionStatus";
import ElectrodeGrid from "@/components/ElectrodeGrid";

const devices = [
  {
    id: "lights-living",
    label: "Living Room",
    icon: (
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5">
        <circle cx="10" cy="8" r="5" />
        <line x1="10" y1="13" x2="10" y2="17" />
        <line x1="7" y1="17" x2="13" y2="17" />
        <line x1="3" y1="8" x2="1" y2="8" />
        <line x1="17" y1="8" x2="19" y2="8" />
        <line x1="5" y1="3" x2="3.5" y2="1.5" />
        <line x1="15" y1="3" x2="16.5" y2="1.5" />
      </svg>
    ),
    defaultValue: "Off",
    activeValue: "On · 80%",
    signal: 98,
  },
  {
    id: "thermostat",
    label: "Thermostat",
    icon: (
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5">
        <rect x="7" y="1" width="6" height="14" rx="3" />
        <circle cx="10" cy="16" r="3" />
        <line x1="10" y1="10" x2="10" y2="14" />
      </svg>
    ),
    defaultValue: "20°C",
    activeValue: "22°C",
    signal: 95,
  },
  {
    id: "lock",
    label: "Front Door",
    icon: (
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5">
        <rect x="4" y="9" width="12" height="9" rx="2" />
        <path d="M7 9V6a3 3 0 0 1 6 0v3" />
        <circle cx="10" cy="14" r="1.5" />
      </svg>
    ),
    defaultValue: "Unlocked",
    activeValue: "Locked",
    signal: 92,
  },
  {
    id: "lights-bedroom",
    label: "Bedroom",
    icon: (
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5">
        <path d="M4 14h12l-2-8H6L4 14z" />
        <line x1="10" y1="14" x2="10" y2="18" />
        <line x1="6" y1="18" x2="14" y2="18" />
      </svg>
    ),
    defaultValue: "Off",
    activeValue: "On · 40%",
    signal: 87,
  },
  {
    id: "music",
    label: "Music",
    icon: (
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5">
        <circle cx="6" cy="15" r="3" />
        <circle cx="14" cy="13" r="3" />
        <line x1="9" y1="15" x2="9" y2="3" />
        <line x1="17" y1="13" x2="17" y2="1" />
        <line x1="9" y1="3" x2="17" y2="1" />
      </svg>
    ),
    defaultValue: "Paused",
    activeValue: "Playing",
    signal: 94,
  },
  {
    id: "garage",
    label: "Garage",
    icon: (
      <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" strokeWidth="1.5">
        <path d="M2 10l8-7 8 7" />
        <rect x="4" y="10" width="12" height="8" />
        <line x1="4" y1="13" x2="16" y2="13" />
        <line x1="4" y1="16" x2="16" y2="16" />
      </svg>
    ),
    defaultValue: "Open",
    activeValue: "Closed",
    signal: 89,
  },
];

const Index = () => {
  const [activeDevices, setActiveDevices] = useState<Set<string>>(new Set());
  const [frequency, setFrequency] = useState(8.4);

  // Simulate live frequency fluctuation
  useEffect(() => {
    const interval = setInterval(() => {
      setFrequency((prev) => {
        const delta = (Math.random() - 0.5) * 0.6;
        return Math.max(4, Math.min(14, prev + delta));
      });
    }, 800);
    return () => clearInterval(interval);
  }, []);

  const toggleDevice = (id: string) => {
    setActiveDevices((prev) => {
      const next = new Set(prev);
      if (next.has(id)) next.delete(id);
      else next.add(id);
      return next;
    });
  };

  const signalStrength = 94;

  return (
    <div className="min-h-screen bg-background overflow-hidden">
      {/* Header */}
      <header className="px-6 py-4 flex items-center justify-between border-b border-border">
        <div className="flex items-center gap-3">
          <motion.div
            animate={{ rotate: 360 }}
            transition={{ duration: 20, repeat: Infinity, ease: "linear" }}
            className="w-8 h-8 rounded-full border border-primary/40 flex items-center justify-center"
          >
            <div className="w-3 h-3 rounded-full bg-primary/60" />
          </motion.div>
          <div>
            <h1 className="text-lg font-semibold tracking-tighter text-foreground">
              Synapse Home
            </h1>
            <p className="text-[10px] font-mono uppercase tracking-[0.2em] text-muted-foreground">
              Direct Intent · Zero Latency
            </p>
          </div>
        </div>

        <div className="flex items-center gap-4 text-[10px] font-mono text-muted-foreground uppercase tracking-wider">
          <span>{activeDevices.size} active</span>
          <span>·</span>
          <span>{new Date().toLocaleTimeString()}</span>
        </div>
      </header>

      <div className="p-6 max-w-[1440px] mx-auto">
        {/* Connection Status */}
        <motion.div
          initial={{ opacity: 0, y: 8 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.1 }}
        >
          <ConnectionStatus />
        </motion.div>

        {/* Main Grid */}
        <div className="mt-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
          {/* Left: Signal Monitor */}
          <div className="lg:col-span-4">
            <div className="surface-recessed p-4">
              <SignalMonitor
                frequency={frequency}
                label="Alpha Wave Dominant"
                signalStrength={signalStrength}
              />
            </div>
            <div className="mt-6">
              <ElectrodeGrid />
            </div>
          </div>

          {/* Center: Device Tiles */}
          <div className="lg:col-span-4">
            <h2 className="text-xs font-mono uppercase tracking-[0.2em] text-muted-foreground mb-4">
              Device Control · Focus to Engage
            </h2>
            <div className="grid grid-cols-2 gap-3">
              {devices.map((device, i) => (
                <motion.div
                  key={device.id}
                  initial={{ opacity: 0, y: 12 }}
                  animate={{ opacity: 1, y: 0 }}
                  transition={{ delay: 0.15 + i * 0.05 }}
                >
                  <NeuralTile
                    label={device.label}
                    icon={device.icon}
                    value={activeDevices.has(device.id) ? device.activeValue : device.defaultValue}
                    signal={device.signal}
                    isActive={activeDevices.has(device.id)}
                    onTrigger={() => toggleDevice(device.id)}
                  />
                </motion.div>
              ))}
            </div>
          </div>

          {/* Right: Neural History */}
          <div className="lg:col-span-4">
            <NeuralHistory />
          </div>
        </div>
      </div>
    </div>
  );
};

export default Index;
