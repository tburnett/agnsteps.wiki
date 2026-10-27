This runs multiple instances of the code to partition bayseian blocks with errors ranging from 0.5% to 10%. It then both displays the results on a table and describes the error and plots block count and TSvar against penalty. This can be used to examine the point at which error makes a large jump, if that exists.

`# Re-run Bayesian Blocks with penalties from 0.5% through 10%.
penalties = np.arange(0.005, 0.1001, 0.005)
penalty_results = []

for penalty in penalties:
    bb = wtl.bb_view(p0=float(penalty))
    fits = bb.fits
    penalty_results.append({
        "penalty_percent": penalty * 100,
        "blocks": len(fits),
        "tsvar": float(TS(fits)),
        "step_ratio": float(fits.fit.iloc[-1].flux / fits.fit.iloc[0].flux),
        "step_mjd": float(fits.t.iloc[0] + fits.tw.iloc[0] / 2),
    })

penalty_results = pd.DataFrame(penalty_results)
print("Bayesian Blocks results by penalty:")
display(penalty_results.round(3))

averaged_results = penalty_results[["blocks", "tsvar", "step_ratio", "step_mjd"]].mean()
print("\nMean results across penalty settings:")
display(averaged_results.rename("mean").to_frame().round(3))

fig, axes = plt.subplots(2, 1, figsize=(8, 6), sharex=True)
axes[0].plot(penalty_results.penalty_percent, penalty_results.blocks, marker="o")
axes[0].axhline(penalty_results.blocks.mean(), color="gray", linestyle="--", label="Mean")
axes[0].set_ylabel("Number of blocks")
axes[0].legend()
axes[1].plot(penalty_results.penalty_percent, penalty_results.tsvar, marker="o", color="darkorange")
axes[1].axhline(penalty_results.tsvar.mean(), color="gray", linestyle="--", label="Mean")
axes[1].set(xlabel="Penalty (%)", ylabel="TSvar")
axes[1].legend()
fig.suptitle("Bayesian Blocks sensitivity to penalty")
fig.tight_layout()
plt.show()`

# Results
<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>mean</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>blocks</th>
      <td>7.450</td>
    </tr>
    <tr>
      <th>tsvar</th>
      <td>87.848</td>
    </tr>
    <tr>
      <th>step_ratio</th>
      <td>0.995</td>
    </tr>
    <tr>
      <th>step_mjd</th>
      <td>55361.650</td>
    </tr>
  </tbody>
</table>
</div>
<img width="777" height="586" alt="image" src="https://github.com/user-attachments/assets/2483ed79-6beb-45bb-9085-9342beaef700" />
