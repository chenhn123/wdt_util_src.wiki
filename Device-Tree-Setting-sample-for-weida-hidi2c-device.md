&i2c0 {

	touchscreen@2c {
		compatible = "hid-over-i2c";
		reg = <0x2c>;
		pinctrl-names = "default";
		pinctrl-0 = <&touchscreen_pins>;
		interrupts-extended = <&pio 155 IRQ_TYPE_LEVEL_LOW>;
		post-power-on-delay-ms = <200>;
		hid-descr-addr = <0x0020>;
	};

};