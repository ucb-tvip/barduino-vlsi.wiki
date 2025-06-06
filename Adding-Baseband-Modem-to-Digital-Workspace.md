Here are the steps to adding the baseband modem to the digital workspace. 


1. Copy generators/baseband into your repo

<img width="217" alt="Screenshot 2025-06-06 at 2 28 00 PM" src="https://github.com/user-attachments/assets/c973878f-4d1e-4340-8d67-ba45cae17d41" />

2. Add WithBasebandModemPunchthrough class to IObinders.scala


import baseband.{CanHavePeripheryBasebandModem, BasebandModemAnalogIO, BasebandModemIntraIO, BasebandModemParams}
class WithBasebandModemPunchthrough(params: BasebandModemParams = BasebandModemParams()) extends OverrideIOBinder({
  (system: CanHavePeripheryBasebandModem) => {
    val chiptop_clock_port = IO(Input(Clock())).suggestName("bm_clock_in")

    val clockPort = if (system.analog_bm_clock_pin != null) {
      system.analog_bm_clock_pin := chiptop_clock_port
      Seq(ClockPort(() => chiptop_clock_port, freqMHz = 32.0))
    } else {
      chiptop_clock_port := false.B.asClock
      Nil
    }

    val (bmPorts, cells) = system.bm_ios.map { a =>
      val io = IO(new BasebandModemIntraIO(params)).suggestName("bm_block")


      // Tie off the IO *in ChipTop*, so elaboration passes
       io.lo_div8_clock := false.B
       io.data.rx.i.data := 0.U
       io.data.rx.q.data := 0.U
       io.data.rx.i.valid := false.B
       io.data.rx.q.valid := false.B
       io.tuning.trim.g1 := 0.U


      // Optional bump wiring (if needed)
      // val (_, bbRxIO) = IOCell.generateIOFromSignal(a.bump.offChipMode.rx, "io_baseband_offChipMode_rx")
      // val (_, bbTxIO) = IOCell.generateIOFromSignal(a.bump.offChipMode.tx, "io_baseband_offChipMode_tx")
      // val bumpCells = bbRxIO ++ bbTxIO

      a.intra.lo_div8_clock := io.lo_div8_clock
      a.intra.data.rx.i.data := io.data.rx.i.data
      a.intra.data.rx.q.data := io.data.rx.q.data
      a.intra.data.rx.i.valid := io.data.rx.i.valid
      a.intra.data.rx.q.valid := io.data.rx.q.valid
      a.intra.data.tx <> io.data.tx
      a.intra.data.tuning <> io.data.tuning
      a.intra.tuning.trim.g1 := io.tuning.trim.g1

      (Seq(BasebandModemAnalogPort(() => io)), Nil) // no bump cells
    }.getOrElse((Nil, Nil))

    (bmPorts ++ clockPort, cells)
  }
})


